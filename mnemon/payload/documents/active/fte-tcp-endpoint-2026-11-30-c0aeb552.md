---
id: "c0aeb552-bb96-4a1a-aec7-4e308510f81c"
title: "FTE 心跳与定时器机制参考：tcp_endpoint 双定时器、周期来源与七条边界风险（2026-11-30）"
description: "gt_trunk FTE/DYS-FRAMEWORK 心跳机制参考：send_timer_ 自续期与 detect_timer_ 2× 看门狗的分工、三方周期来源（服务端被客户端登录报文覆盖）、网关 10s vs 5s 差异，以及无 SO_KEEPALIVE、超时回调 sleep(1)、write_lock_ 共用等边界风险与代码地图。"
status: "active"
created_at: "2026-11-30T07:11:33.556Z"
updated_at: "2026-11-30T07:11:33.556Z"
content_hash: "d4923a4bac2d2f0c84794851388e36c4176762a060e2933da4e8add82c3f3e71"
source_paths:
  - "svn_work/01-环境与部署/257_FTE心跳与定时器机制_20261130.md"
  - "DYS-FRAMEWORK/fte/include/tech/network/tcp_endpoint.h"
  - "DYS-FRAMEWORK/fte/fte/src/business/ccu_trade_impl.cpp"
  - "DYS-FRAMEWORK/fte/fte/src/exch/uplink_biz_processor.cpp"
  - "DYS-FRAMEWORK/fte/fte/src/exch/sh_handler.cpp"
  - "svn_work/02-API侧性能优化/136_热路径日志与心跳剥离性能复测_20261117.md"
  - "svn_work/03-柜台时延与优化/167_API侧定时器优化收益复现与归因纠正_20261121.md"
session_ids:
  - "c00f10fa-152e-43e0-b488-e57cc3971c23"
memory_body_ids:
  []
---

# FTE 心跳与定时器机制参考（研究记录 2026-11-30）

仓库内产出：`svn_work/01-环境与部署/257_FTE心跳与定时器机制_20261130.md`（356 行，14 节，含 2 个 mermaid 时序图 + 1 个看门狗流程图 + 1 张 ASCII 甬道图）。

性能优化侧的实测与提交细节见既有 Document：
- `89894ee1-259f-418b-bd0d-6d834b65f78e`（去重装 + 自续期的因果与 A/B 数据）
- `d2ca6007-c97e-49be-8225-ca2d451a7c8c`（三文件 SVN 提交手册；`HB_LEGACY_RESET` 已被用户决定废弃）

本文只记**机制**，不重复优化过程与数字。

## 1. 三条反直觉结论

| # | 结论 | 证据位置 |
|:-:|---|---|
| 1 | **心跳不回包**：收到 `kPktNewHeartBeat` 仅 `LOG_DEBUG` 后丢弃，双方各发各的 | 服务端 `ccu_trade_impl.cpp:185`；客户端 `process_heart_beat()` 空实现 `ute_client_handler_impl.cpp:3318` |
| 2 | **服务端探活周期由客户端登录报文决定**：`DealLogon` / `DealGatewayLogon` 把 `logon_req.heart_bt_int` 直接写回 `heart_period_` | `uplink_biz_processor.cpp:210–213`、`:379` |
| 3 | **看门狗是 2× 周期，且任何数据都重置**（不分辨是不是心跳） | `tcp_endpoint.h:782`（`get_period_milli() * 2`）；重置点 `:483 / :577 / :630` |

结论 2 的直接后果：**服务端会「莫名其妙每 20 秒断链」**——客户端填 10s，服务端就以 10s 发心跳、20s 判死；客户端很久没登录或登录报文被改都会触发。代码里仍留 `TODO 是否判断统一接入不重置心跳间隔`（`uplink_biz_processor.cpp:209`），说明网关模式下该不该沿用客户端周期**尚未定论**，排障以实测周期为准。

## 2. 两个定时器的分工

| 定时器 | 周期 | 语义 |
|---|---|---|
| `send_timer_` | `period` | 到期 `send_hb_message()` → **回调内自续期**（`tcp_endpoint.h:843`）；`write()` 自 2026-11-17 起完全不碰定时器 |
| `detect_timer_` | **`2 × period`** | 一次性看门狗 → 到期 `kHeartbeatTimeout` → `on_event` → `do_close()` → `DoLogOut()` 清登录态、释放 unit |

周期来源三方各不相同：

| 角色 | 默认周期 | 覆盖方式 |
|---|---:|---|
| FTE 服务端 | 5000 ms | `DealLogon()` 内 `output = logon_req.heart_bt_int` **覆盖** `heart_period_`（`uplink_biz_processor.cpp:210–213`） |
| API 客户端 | 5000 ms（`HeartbeatIntervalMilli`） | 配置项 |
| 交易所网关（SH/SZ） | 10000 ms（`sh_handler.cpp:105` 的 `heartbeat_(10000)`） | 复用同一模板，仅报文格式不同；`:66` 把 `heart_bt_int` 填进交易所登录报文 |

客户端另有两个**与心跳无关**的连接类定时器，排障时容易混淆：

| 定时器 | 周期 | 作用 | 位置 |
|---|---|---|---|
| `check_connect_timeout_timer_` | `ConnectTimeoutMilli` | 建链超时 → `kUTEConnectTimeout` + 关 socket | `ute_client_impl.cpp:97–173` |
| 重连等待定时器 | `ReconnectDelayMilli` | 延时后再发起 `g_engine.connect()` | `ute_client_impl.cpp:175–200` |

## 3. 稳态全流程

```
① 登录协商：C→S LogOnReq(heart_bt_int=5000) → S: heart_period_=5000 → register_detect_timer(2×5000) → LogOnAns
② 稳态：双向各自每 period 发 kPktNewHeartBeat，互不回包；对端 read 即重置 detect_timer
③ 静默：S 2×period 未收到 C 任何数据 → kHeartbeatTimeout → on_event → do_close → DoLogOut → FIN/RST
   → C 侧 kEndpointClosed → DoReconnect()
```

一帧心跳的甬道（定时器层 → 组包层 → 发送层 → 对端接收层）：
`async_wait` 到期 → `send_hb_message()` 组 `kPktNewHeartBeat`（12B） → `write()` 取 `pthread_spin_lock(write_lock_)` → `asio::write` 同步写 → 解锁 → 回调尾部 `register_send_timer()` 自续期。

## 4. 七条边界与风险（均可代码定位）

1. `heart_bt_int` **无 0 / 超大值校验** → 传 0 会立即到期，形成「看门狗风暴」（代码推断，未实测）。
2. 判定延迟天然 ≥ `2 × period`：拔网线、被杀进程都要等两拍才判死。
3. 全仓 `grep -rn "SO_KEEPALIVE\|keep_alive"` **无命中** → 未启用 TCP keepalive，断电/交换机静默丢包等半开连接**只能靠应用层心跳发现**。
4. **客户端超时回调里 `sleep(1)`**（`ute_client_impl.cpp:506–513`），该回调跑在 io 线程上 → 阻塞整个 io 线程 1 秒，多连接场景下拖慢其他连接的心跳与收包。历史遗留，改动前需评估行为兼容性。
5. 时钟源不统一：boost 版 `deadline_timer`（系统时钟，NTP 跳变会影响周期）vs no_boost 版 `steady_timer`。
6. 心跳与委托**共用 `write_lock_` 自旋锁**，心跳发送会计入写路径竞争。
7. 单向探活——「本地没报错」不代表对端没判你死。

## 5. 排障口径

- 「每 20 秒断链一次」= 恰好 `2 × 心跳周期(10s)` → 指向 detect 超时逻辑，而非网络抖动。
- 「`Heartbeat timeout` 多但 `Send heartbeat` 为 0」→ 发送侧定时器没跑起来（自续期缺失的典型形态）。
- 短词（「断链」「双峰」）在 `00_文档导引` / 现象索引里更容易命中；索引条目按**现象**建，按**主题**归档。
