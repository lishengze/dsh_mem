---
id: "c2edad6b-15d1-4383-b104-ef12552bbf40"
title: "上行委托 NIC→NIC 延时与定时器优化的因果纠正：窗口内是 detect_timer，且该改造未入库（2026-12-02）"
description: "gt_trunk FTE 排障结论：上行委托延时（包1落网卡→包2离网卡）里被优化的是收包看门狗 detect_timer（read 回调内每包重装），不是 write() 之后的 send_timer；并记录 199/200/203 描述的 last_recv_ns_/DETECT_LEGACY_RESET 改造在仓库与 git 全历史中均不存在，属现场临时构建。"
status: "active"
created_at: "2026-12-02T02:47:20.854Z"
updated_at: "2026-12-02T02:47:20.854Z"
content_hash: "8b749de965557d2fac9497785d42043820a452bd8737565250947e147cb308c1"
source_paths:
  - "svn_work/03-柜台时延与优化/199_定时器优化收益组成与代码级分析_20261125.md"
  - "svn_work/03-柜台时延与优化/200_FTE时延优化分层实测_定时器与负载对比_20261125.md"
  - "svn_work/03-柜台时延与优化/203_定时器优化API与FTE收益差异根因分析_20261125.md"
  - "svn_work/01-环境与部署/257_FTE心跳与定时器机制_20261130.md"
  - "DYS-FRAMEWORK/fte/include/tech/network/tcp_endpoint.h"
session_ids:
  - "54649206-82ea-4c18-a4d9-1564b88398f7"
memory_body_ids:
  []
---

# 上行委托 NIC→NIC 延时与定时器优化的因果纠正

> 日期：2026-12-02
> 用户疑问：**定时器优化的调用点在 `asio::write()` 之后，为什么会影响「网卡到网卡」的上行委托延时？**（统计口径 = 网卡收到 API 请求包1 → 网卡再收到柜台请求包2，不含 `write()` 之后的处理）
> 结论：**窗口内被优化掉的是 `detect_timer`（收包看门狗，在 `read()` 回调里每包重装），不是 `write()` 之后的 `send_timer`；而且这段 detect 改造在当前入库代码与 git 全历史中都不存在，只存在于 49 现场的临时构建里。**

关联文档：`c0aeb552-bb96-4a1a-aec7-4e308510f81c`（`tcp_endpoint` 双定时器分工 / 周期来源 / 边界风险）、`89894ee1-259f-418b-bd0d-6d834b65f78e`（API 侧去掉每笔重装 + 自续期）。

## 1. 两个定时器分属窗口内外

| 定时器 | 旧实现位置 | 新版做法 | 是否在「包1 落网卡 → 包2 离网卡」窗口内 |
|---|---|---|:--:|
| `detect_timer`（收包看门狗，阈值 `2×period`） | 收包路径每包重装（文档记 `:493 / :590 / :646`） | 只写 `last_recv_ns_`（`steady_clock::now()` 走 vDSO，不陷内核） | ✅ 在窗口内 |
| `send_timer`（发送心跳） | `write()` 成功后每笔重装（`HB_LEGACY_RESET` 开关处） | `async_wait` 回调内自续期 | ❌ 不在（`write` 已返回，包2 已发出） |

时间轴（口径对齐要点）：

```text
[测量起点: 包1 落网卡]
  DPU/协议栈 → epoll → read() 返回
  → register_detect_timer()   ★旧: timerfd_settime + epoll_ctl + std::function 构造析构 ≈0.47µs
                              新: last_recv_ns_ = now()
  → on_message → 业务处理
  → write(包2)                send_timer 的重装在此之后，已出窗口
[测量终点: 包2 离网卡]
```

因此「优化点在 `write()` 之后」的表述只对 `send_timer` 成立；对 NIC→NIC 上行有作用的是 `detect_timer`——它是**收包侧**动作，物理上夹在包1 到达与包2 发出之间。

## 2. 实测拆解印证（200 号文档 §三 / §3.1，单位 ns，n≈46,000/组）

四组配置通过 `start_fte_node.sh` 分开关 `HB_LEGACY_RESET` / `DETECT_LEGACY_RESET` 实现（M0 全旧、M1 只 send 旧、M2 只 detect 旧、L0 全新）。

| 对比 | 上行平均差 | 归因 |
|---|---:|---|
| M0 → M1（detect 变新） | −0.09 µs | **detect_timer**（去掉每包 2 次 syscall） |
| M0 → M2（send 变新） | −0.03 µs | send_timer |
| M0 → L0 | −0.14 µs | 两者合计 |

判读要点：
- 上行收益大头归 detect；send 在上行仅 −0.03 µs，**小于 1 个 DPU 量化档 238 ns**，不能当证据（`200` 自己也注明 P50 全卡 3,099 ns、有意义的信号是 P25 与平均值）。
- `send_timer` 的真正显著收益在**下行长尾**：下行 P90 在 send 旧的组（M0/M1）恒为 33.38 µs，send 变新（M2/L0）立刻降到 4.77~5.25 µs；因为下行每笔要发 3 条回报，`write()` 次数是上行 3 倍。
- 与 `203` 号一致：API 侧 −37%（`SendMessage()` 进入→返回，纯用户态，窗口含 sendmsg + 两次 syscall）与 FTE 侧 −7%（网卡→网卡，窗口含两端网卡 DMA）差异来自**窗口分母不同**，不能互相换算。

## 3. 决定性发现：文档描述的 detect 改造未入库

核查结果（`DYS-FRAMEWORK/fte/include/tech/network/tcp_endpoint.h`）：

| 核查项 | 结果 |
|---|---|
| `grep -n "last_recv_ns_\|DETECT_LEGACY_RESET"` 当前文件 | 0 命中 |
| `git log --all -S "last_recv_ns_"` | 0 条提交 |
| `git log --all -S "DETECT_LEGACY_RESET"` | 仅文档类提交提到该开关名，无代码提交 |
| `gt_svn` / `gt_sit` 工作树 | 该路径下无 `tcp_endpoint.h`，同样 0 命中 |
| 入库代码现状 `:630` 附近 | `this->register_detect_timer();` 每包无条件重装，且位于 `on_message` 之前 |
| 行号偏移 | 文档 493/590/646 vs 当前 483/577/630，整体差十几行 → 文档记录的不是这份树 |

结论：`199 / 200 / 203` 里的 `detect_timer → last_recv_ns_` 改造**只存在于当时 49 机器上跑的构建（很可能是现场本地补丁）**，按仓库代码理解这条因果链永远对不上。

## 4. 复核判据

- 现场确认：`grep -n "last_recv_ns_\|DETECT_LEGACY_RESET" <49上FTE源码>/fte/include/tech/network/tcp_endpoint.h` —— 有命中才是带 detect 优化的构建；无命中则上行那点收益只能归因 DPU 参数（参考 `205`：`--send-lowat 1460` 恰好 238 ns，等于一个量化档），与定时器代码无关。
- 若怀疑 `send_timer` 被改回热路径：`strace -f -c -e trace=timerfd_settime,epoll_ctl -p <pid>`，现版每笔委托应为 0 次 `timerfd_settime`。

## 5. 待办（建议，均未执行）

1. 把 detect 优化入库（`read` 三处改为写时间戳 + 看门狗按 `last_recv_ns_` 判定，保留 `DETECT_LEGACY_RESET` 回退开关），否则文档所述收益在入库代码上不可复现、后续读代码者会重复卡住。
2. 在 `199 / 200 / 203` 开头加醒目标注：「本文对应 49 现场临时构建，`last_recv_ns_` / `DETECT_LEGACY_RESET` 未入库」。

## 6. 一句话

> 被优化的那段不在 `asio::write()` 之后，而是「每收到一个包就执行一次」的收包看门狗重装（`register_detect_timer`）：旧版每包两次系统调用，新版只写一个 vDSO 时间戳；它串在「包1 到达 → 业务处理 → 包2 发出」之间，所以直接计入 NIC→NIC 上行延时。
