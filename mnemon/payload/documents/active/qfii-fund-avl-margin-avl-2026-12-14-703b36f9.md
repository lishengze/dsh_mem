---
id: "703b36f9-70ff-4be7-90a7-98ac35b0cda4"
title: "QFII 成交回报新增 fund_avl/margin_avl 字段：设计决策、结构偏移证据与验证状态（2026-12-14）"
description: "QFII 成交回报（现货/信用/两融）新增资金可用 fund_avl 与保证金可用 margin_avl 的实施方案：4 项决策、6 项改动清单、offsetof 同址证据（ETF 天然不含）、msg_proto 生成链与 inject_perf_fields.py 必跑补丁、26 项单元测试与 ARM 构建结果、x86 全库构建未完成的三条后续路径、42 两棵源码树陷阱。"
status: "active"
created_at: "2026-12-14T06:15:46.203Z"
updated_at: "2026-12-14T06:15:46.203Z"
content_hash: "ae50de4e885198615827588b0b1daced8e75734930c7bcc8cc91d826b3442915"
source_paths:
  - "DYS-FRAMEWORK/gw_external_msg/V2/buildmsg/agw_external.xml"
  - "DYS-FRAMEWORK/gw_external_msg/V2/external/include/gw/external/codec/messages_agw_external.h"
  - "DYS-FRAMEWORK/gw_external_msg/V2/external/src/gw/external/codec/messages_agw_external.cpp"
  - "DYS-FRAMEWORK/api/gw_api_no_boost/api/src/ute_client_handler_impl.cpp"
  - "DYS-FRAMEWORK/api/gw_api_boost/api/src/ute_client_handler_impl.cpp"
  - "DYS-FRAMEWORK/api/gw_api_no_boost/api/test/test_fund_avl_roundtrip.cpp"
  - "svn_work/qfii/400_QFII_成交回报资金可用字段_开发与测试_20261214.md"
session_ids:
  - "fc8a70a6-d53d-4df5-be9d-a5785ba8124b"
memory_body_ids:
  []
---

# QFII 成交回报新增 fund_avl / margin_avl（2026-12-14）

在 QFII 成交回报中增加「资金可用」与「保证金可用」两个金额字段，供客户端在成交即时获取可用资金，而不必再发资金查询报文。本文保存设计决策与实测证据，作为后续复测/上线/排期的事实来源。

相关既有 Managed Document：`973d3b47-07c3-4fbc-8523-5587711ccac8`（`messages_agw_external.h` 中成交回报类继承链与字段语义）；`e29e0f3b-3ebd-4dc9-8332-23488b558f12`（同两个 `ute_client_handler_impl` 文件的 ETF 发送链路缺失）。

## 1. 四项已确认决策

| # | 决策 | 落地 |
|---|---|---|
| ① | 只覆盖现货 / 信用 / 两融三类成交回报，不改基类 | 仅 3 个 `<Message>` 增加字段，基类 `AgwMsgTradeExecutionReport` 未动 |
| ② | 不为 `_v1` 版本做同步改造 | `_v1` 未改 |
| ③ | 报单应答 / 撤单应答不加该字段 | `AgwMsgOrderStatusAck` 未动 |
| ④ | `margin_avl = 0` 用数值本身表达，不额外加标志位 | 无新增标志位 |

## 2. 改动清单（6 项，已提交）

| 文件 | 改动 |
|---|---|
| `gw_external_msg/V2/buildmsg/agw_external.xml` | 现货 `210115` / 信用 `7200715` / 两融 `7201715` 三个 Message 内各加 `fund_avl` + `margin_avl`（类型 `Amt_def`） |
| `gw_external_msg/V2/external/include/gw/external/codec/messages_agw_external.h` | 生成器重新生成，+6 行字段 |
| `gw_external_msg/V2/external/src/gw/external/codec/messages_agw_external.cpp` | 同步重新生成（encode/decode） |
| `api/gw_api_no_boost/api/src/ute_client_handler_impl.cpp` | 3 处赋值（约 1562 / 1632 / 1702） |
| `api/gw_api_boost/api/src/ute_client_handler_impl.cpp` | 同上（约 1564 / 1634 / 1704） |
| `api/gw_api_no_boost/api/test/test_fund_avl_roundtrip.cpp` | 新增单元测试（26 断言） |

提交：`78e04ae91 feat(qfii): 成交回报增加 fund_avl/margin_avl`（分支 `test_qfii`，5 改 + 1 新增）；文档提交 `e0314ebfb`。

## 3. 关键结构证据：ETF 天然不含这两个字段

用真实头文件编译测得（`#pragma pack(1)` 前提下）：

```
sizeof(ConstituentStock) = 52
offsetof(OrdERInfo, fund_avl)        = 254   ← 与 constituent_stock 起点完全相同
offsetof(OrdERInfo, margin_avl)      = 262
TradeOrderER 内绝对偏移：fund_avl = 324，fixed_size（成分股起点）= 324
```

ETF 下发 `body_size = fixed_size + 成分股数 × 52`，两个字段的地址区间被成分股数据**覆盖**，因此 ETF 一定不会携带有效值。「只用于现货和两融成交回报」是**结构布局的天然保证，不需要运行时判断业务类型** —— 这是本方案能只用 6 行改动成立的原因，也是排查时不要误加 `if (is_etf)` 的理由（加了反而会引入新分支与偏移判断）。

注意 FTE 与 API 是两套结构：FTE 侧 `OrdERInfo` 在 `fte/include/message/gw_external_message.h` 手工维护，XML 只生成 API 侧 `atp::gw::AgwMsg*`。因此 XML 改动**不影响 ute**（无需重编），只影响 `libagw_external_msg.so` —— 构建日志里 `ute` 未重编是预期行为，不是漏编。

## 4. 生成链与不可省略的补丁

- `msg_proto` 生成器是 **ARM aarch64 可执行**（`DYS-FRAMEWORK/msg_parser/dev_resource/msg_proto`），x86 开发机跑不了。改 XML 必须在 49/91 上生成（需 python2.7 UCS4），再把生成的 `.h/.cpp` 同步回本机 git。
  用法：`msg_proto -c -i buildmsg/agw_external.xml -o <include目录> -d <src目录>`
- 生成会**覆盖手工注入的性能打点**：本次比对 `+6` 行（预期新增）与 `-10` 行（预期丢失）。生成后必须重跑 `python3 V2/inject_perf_fields.py <messages_agw_external.h>`，否则 `api_arrive_time_ns` 等静默消失。比对 diff 时必须区分「预期新增」与「预期丢失需恢复」。
- XML 内**已存在同名 `fund_avl`**（资金查询报文），加字段脚本的幂等判定必须限定在目标 `<Message>` 内，否则首次会误判「已存在」而整批跳过（本次确实踩到，表现为 XML 三处计数为 0）。

## 5. 验证状态

**通过：单元测试 26 PASS / 0 FAIL**（`test_fund_avl_roundtrip.cpp`）

| 组 | 覆盖 | 结果 |
|---|---|---|
| T2 偏移 | 同址 + `margin_avl = fund_avl + 8` | PASS ×2 |
| T1 现货(1) | 12345 / 67890 往返 + API 赋值 | PASS ×4 |
| T1 信用(200) | 11111 / 22222 | PASS ×4 |
| T1 两融(201) | 33333 / 44444 | PASS ×4 |
| T1 零值 | 0 / 0（非 QFII 分区） | PASS ×4 |
| T1 边界 | 999999999 / -12345（保证金可为负） | PASS ×4 |
| T3 ETF | 同址覆盖四项断言 | PASS ×4 |

**通过：ARM 侧全量构建**（42 上 `build_nb`，`Built target agw_external_msg`，实测 48s，`ute` 按预期不重编）。

**未完成：x86 全库链接与端到端（T4）**。include 路径逐层暴露 5 轮（`tcp_engine.h` → `tcp_endpoint.h` → `asio/*.ipp` → `abf::util` → `agw_order_helper.h`），判定为**环境缺失而非代码缺陷**，按规则停止。三条后续路径（需业务方选一）：

| 方案 | 做法 | 代价 |
|---|---|---|
| A（推荐） | 把 qfii 的 `gw_external_msg/V2` 全套（含 `types_agw_external.h`）同步到 `api_test`，版本一致后构建 | 同步 ~10min + 构建 ~20min |
| B | 给 `qfii_allh` 补 `CMakeLists`（从 `api_test` 复制并调路径） | 中等 |
| C | 恢复历史手工 g++ 脚本（per-file 编译 + 链接） | 中等，无 CMake 依赖 |

## 6. 环境陷阱（42 机上有两棵完全不同的树）

| 树 | 状态 | 结论 |
|---|---|---|
| `/home/lsz/code/api_test` | 有 `build_nb` 等现成 cmake 构建目录（`agwapi_no_boost` 全量可编，实测 16m25s），但 `types_agw_external.h` **缺 `SessionID_def`**，与 qfii XML 不同版本 | 套用 qfii XML 后生成报 `session_id` 未声明 → 已完整回滚（5 文件从 `/home/lsz/bak_api_test_fa_215719` 还原，`p->fund_avl` 计数归 0） |
| `/home/lsz/qfii_allh` | 与 qfii 版本匹配（types 含 `SessionID_def`），但**无 `CMakeLists`**（纯源码镜像，历史靠手工 g++） | 只能做 x86 逐文件编译验证，全库链接需补构建文件 |

教训：**动手前先比对两棵树的 `types_agw_external.h`**；跨树同名文件版本可能不同，混用会在生成阶段以「某字段/类型未声明」的形式爆出来。

## 7. 其他可复用教训

- 42 上不能用反向 ssh 到 49（免密只有 49→42 一个方向）→ 推送模式：在 49 上 `ssh 42` 推文件，再在 42 上构建。
- 通过 409 远程执行长脚本时，引号/`$` 转义会反复出错（`^CMAKE_BUILD_TYPE: command not found`、`awk 未结束的字符串`）；**改用落地脚本文件 + 参数化路径**再执行，比在命令行里拼转义快得多。
- 测试断言必须统一参照系：首轮混用相对偏移与绝对偏移，得出 2 个假失败；后续全部以 `offsetof` 与 `sizeof` 的绝对值断言。
- 改动前先备份是硬要求 —— 正因备份，`api_test` 的版本冲突才能 5 文件完整回滚、不留坏构建树。

## 8. 产物

| 项 | 状态 |
|---|---|
| QFII 代码 | 已提交并推送 `test_qfii`（`78e04ae91`） |
| 400 文档 | `svn_work/qfii/400_QFII_成交回报资金可用字段_开发与测试_20261214.md`（256 行，已登记为 QFII 专题第 9 篇） |
| work_log | 已追加 |
| x86 全库构建 + T4 端到端 | 待选方案 A/B/C 后继续 |
