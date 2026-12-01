---
id: "59ff06a2-5bc9-41ec-883b-c3af4d8a950c"
title: "CLOCK→URC 时间片联调打通：组播路由修法、epoch 字节序缺陷与验证判据（2026-12-01）"
description: "URC 侧 TimeSlice 从「端点已建但不推进」到「CurrentTime 每 10ms 推进」的完整排查与修法：组播 239.0.0.106 需要显式路由才能入组、CLOCK 的 PktTimeSlice 与 URC 解码字节序不一致导致的 9.15e18 错值及其兼容修法、以及每层可独立验证的证据链与后续风险规则前置条件。"
status: "active"
created_at: "2026-12-01T05:59:09.842Z"
updated_at: "2026-12-01T05:59:09.842Z"
content_hash: "5ec7fa139d94bacbc71312862f2abc4ec3460786c7de4ca8192385b17f3092d7"
source_paths:
  - "urc/src/exch_business_manager.cpp"
  - "urc/src/ami_application.cpp"
  - "urc/src/cum_risk_info_mgr.cpp"
  - "DYS-FRAMEWORK/common_grc/util/include/messages_atp_grc.h"
  - "svn_work/07-URC组件专题/261_CLOCK时间片组件_架构与数据流转_20261201.md"
session_ids:
  - "14305dfa-826c-431c-9ab5-cb4912f8c185"
memory_body_ids:
  []
---

# CLOCK → URC 时间片联调打通（2026-12-01）

> 关联文档：`5624f6d5-6c86-431a-a0de-57964b4088bf`（TimeSlice 走组播、旧 TCP 计数口径是错的——本文补上该文档 §2 遗留的「下一步」实际解法与一个字节序缺陷）、
> `dba83d80-57e8-4fd0-bb74-6abcb3c2ff93`（259 号：`current_time_` 恒为 0 的修复与「必须有 800001 时钟源」的运行依赖）、
> `de384aac-d306-428c-ad9b-a20a5abdf15f`（CLOCK CMake 移植与 121 环境缺口）。
> 项目内正式记录：`svn_work/07-URC组件专题/261_CLOCK时间片组件_架构与数据流转_20261201.md` §八·补3（提交 `67fd5b6d3`）。

## 1. 结论

URC 的 `urc::CurrentTime` 已从「节点常量 0」变为**每 10 ms 推进一次、数值等于真实 epoch 毫秒**。此前 `cum_risk_info_mgr.cpp` 中 5 处 `CurrentTime::GetCurrentTime()`（交易日/时段判断）在恒为 0 时全在空转，现在才真正生效。整条链路可用「五层证据」逐层独立验证（见 §4）。

## 2. 组播是必须先解决的传输层前提，不是排查结论的终点

- AMI 把 TimeSlice tier 绑到组播组：日志 `Receiver information (TimeSlice_1_CLOCK_1_101_11_Singleton 239.0.0.106 ...)`。
- **光有 `ip route` 之外什么都没配时，`/proc/net/igmp` 里看不到该组成员、`ss -u -a` 无对应 socket** → URC 根本没入组。
- 修法（最小）：`ip route add 239.0.0.0/8 dev lo`，随后 `/proc/net/igmp` 的 `lo` 出现 `6A0000EF`（= 239.0.0.106）。
- 发布侧同时可证：`tcpdump -i lo 'udp dst port 29999'` 看到 `127.0.0.1.42603 > 239.0.0.106.29999 UDP 56B`，每 10 ms 一条；CLOCK 日志 `Send EpochTime` 增量 300 条 / 3 s = 100 条/s。
- 判据：**「端点已建 + 发布速率正确 + 组里没成员」是配置层问题；「组里有人 + 仍不推进」才轮到代码/协议层。** 不要再用 URC→DS 的 TCP socket 字节计数判断是否收到时间片（该口径必然为 0 增长）。

## 3. 真缺陷：epoch 字节序不一致（单调守卫会掩盖它）

- 首版打通后解出的值是 `9150449331747225600`（~9.15e18），明显溢出真实时间量级。
- 抓包原文字节 `... 08 00 00 00 | 84 88 f2 2f a2 01 00 00` 表明 CLOCK 侧 `PktTimeSlice::Encode` 写的是**主机小端** int64（`1.796e12` ms），而 URC 按**大端**逐字节拼装（`exch_business_manager.cpp` 的 `kTimeSlice` 分支）。
- 修法：两种读数都算，取落在 `[1e12, 4e12]`（约 2001–2096 年）区间的那个；两端都不合理时再走守卫。这样同时兼容协议默认（大端，`messages_atp_grc.h` 中 `EpochTime_def` 为相对 1970 的毫秒数）与 CLOCK 当前实现。
- **可复用教训：单调性守卫（`epoch <= 当前` 则忽略）只能证明「数值在变大」，不能证明「数值是对的」。** 凡是带单调守卫的时间/序号推进，必须另做一次量级/范围合理性校验，否则错值会被静默接受并污染所有读 `CurrentTime` 的规则。

## 4. 五层验证链（每层都能独立复现）

| 层 | 观测命令/日志 | 通过判据 |
|---|---|---|
| 发布速率 | CLOCK 日志 `Send EpochTime` 计数 | 3 s 增 300 条 = 100 条/s（对应 `--time_slice 10`） |
| 报文 | `tcpdump -i lo 'udp dst port 29999'` | `→ 239.0.0.106.29999`，间隔 10 ms |
| 入组 | `/proc/net/igmp` 的 `lo` 段 | 出现 `6A0000EF` |
| 端点 | URC 日志 | `rx endpoint TimeSlice` |
| 时间推进 | URC Trace 日志 `business time slice \| advance current time to <epoch>` | 相邻两条相差 10000，且 epoch 可反解为日志时间戳 |

临时把 `run_scenario.sh` 的 `-l Info` 调成 `-l Trace` 即可拿到最后一层证据（已还原，不必改代码加日志）。

## 5. 环境边角

- CLOCK 用 `--start_mode 1` 会直接 FATAL（`TradeDay=0`）：`CurrentDate()` 只对模式 5/6 返回真。改用 `--start_mode 5` 并由命令行给 `--time_slice`。
- DS 侧：新增 `Context/CLOCK_1_101_11`（及 `_Singleton`，`TxEndpoints=["InsResult:1","TimeSlice:1"]`），给 `URC_1_101_11` 的 `RxEndpoints` 加 `TimeSlice:1`；`domain_server -i <config>` **在线导入即可，不必重启**，`-e` 导出可核对。
- 回滚材料：`domainserver_*.config.bak_20261201`。

## 6. 下一步（已提出，未执行）

用时间片做**断流保护**风控规则：记录最近一次时间片到达的本地时刻，超过 `N × TimeSlice`（默认 500 ms）未收到则拒单并给专门 reason code。验证方式：压测 → `pkill clock` → 观察拒单率 0→100% 且出现特定 reason → 重启 clock → 恢复 0。注意这是**单调/窗口类规则的第一个真实用例**，实现时要避免把「本地墙钟」与「时间片时间」混用。
