---
id: "5624f6d5-6c86-431a-a0de-57964b4088bf"
title: "FTE 抓包 exact 配对不可行与 CLOCK TimeSlice 组播口径（2026-12-01 源码级校核）"
description: "源码级两处校正：深圳 FillOrderFieldsSZ 的 client_seq_id 挂在 FTE_LATENCY（默认 OFF）而上海挂在 FTE_NETCARD_TEST，故 19143 现货 exact 配对必然 0 匹配、重编 ute 无效；CLOCK TimeSlice 走组播 239.0.0.106，此前用 TCP 计数器判「未收到」是错口径。"
status: "active"
created_at: "2026-12-01T05:55:51.525Z"
updated_at: "2026-12-01T05:55:51.525Z"
content_hash: "291b8fb7825df8d1e12b711fd0e9cc282fd4df4037f4c5a9d219b7b5cadd236d"
source_paths:
  - "DYS-FRAMEWORK/fte/fte/src/business/uplink_biz_processor.cpp"
  - "DYS-FRAMEWORK/fte/fte/CMakeLists.txt"
  - "DYS-FRAMEWORK/fte/fte/include/tech/sample_timepoints.h"
session_ids:
  - "c2e9d55c-6b32-453d-883f-113ce020885c"
memory_body_ids:
  []
---

# FTE 抓包 exact 配对不可行与 CLOCK TimeSlice 组播口径（2026-12-01）

> 来源：2026-12-01 对 `gt_trunk` 知识库/工作日志的通读 + 两处源码实读（`uplink_biz_processor.cpp`、`fte/CMakeLists.txt`、`tech/sample_timepoints.h`）。
> 关联文档：`7ac70097-2834-4a17-a739-684a773422f2`（258 号：三组件复测与「exact 需 FTE_NETCARD_TEST」的原始表述，本文对其一处结论做**更正**）、
> `be0acf9d-a62f-48ea-bd85-219f553ddf92`（gt_trunk 体系与 URC 优化现状、报数口径纪律）。

## 1. 深圳侧 `client_seq_id` 永不回填 —— exact 配对不是「重编就能解决」

`fte_perf_capture` 的场景①精确配对依赖 FTE 把 `client_seq_id` 回填进交易所报盘报文的 `user_info`。源码里两侧的编译条件**不对称**：

| 市场 | 位置 | 生效条件 | 默认构建下是否回填 |
|---|---|---|---|
| 上海 | `uplink_biz_processor.cpp` `FillOrderFieldsSH`（1429/1434 行附近） | `#ifdef FTE_NETCARD_TEST` | ✅ 生效 |
| **深圳** | `uplink_biz_processor.cpp` `FillOrderFieldsSZ`（1366 行附近） | **`#ifdef FTE_LATENCY`** | ❌ **不生效** |

宏的来源不对称：

- `fte/fte/CMakeLists.txt:111` → `add_definitions(-DFTE_NETCARD_TEST)`，**无条件定义**，恒开启。
- `fte/fte/CMakeLists.txt:101` → `add_definitions(-DFTE_LATENCY)`，仅在 `option(FTE_ENABLE_LATENCY ...)` 打开时生效，该 option **默认 OFF**（文件内注释：开启后每笔委托输出一条 `LOG_ERROR`，实测 1000TPS 下抓包时延从 ~5 µs 劣化到 ~40 µs 级，性能测试必须用关闭打点的 Release）。

**推论（更正 258 号一处口径）**：委托流走 `121:19143`（深圳现货链路）时，`client_seq_id` 恒为 0，精确模式**必然 0 匹配，与 ute 二进制新旧无关**——「重编 ute 开启宏」只对上海侧成立。看到「无匹配样本（请确认 FTE 已开启 FTE_NETCARD_TEST 宏）」的提示时，不要去重编。

两条出路：

1. **继续用 `--fuzzy`（推荐，已实测 20,000/20,000 全配）**：FIFO 配对代替精确关联，结论强度降一档，须在报告里显式声明。
2. 把 `FillOrderFieldsSZ` 那 3 行 `memcpy` 也挂到 `#ifdef FTE_NETCARD_TEST` 下（与上海同写法，无日志开销）；但前提仍是先解决 §3 的构建源问题。

**反模式**：为了凑 exact 配对去开 `FTE_ENABLE_LATENCY`——会把被测对象本身拉慢一个量级，测出来的数不可用。

## 2. CLOCK TimeSlice 走组播，旧观测口径是错的

- AMI 日志打出 `TimeSlice_1_CLOCK_1_101_11_Singleton 239.0.0.106` → TimeSlice 通道是**组播**（239.0.0.0/8），不是此前假设的点对点 TCP。
- 因此「用 TCP socket 计数器查不到流量 → 判定 URC 没收到」是**错误的观测口径**；URC 侧确实已建 `rx endpoint TimeSlice`。
- 真实表征是 `current_time_` 仍为 0（时间窗口类风控规则形同虚设），对应两类可能：URC 未加入 239.0.0.0/8 组播组，或缺少组播路由。
- 下一步：先配组播路由/入组，或把 tier 改为单播；**不要继续在「URC 端点是否建立」上排查**（该问题已关闭）。发布速率侧已验证：TimeSlice=10 ms 时 100 条/s 精确达标。

## 3. 49 上 FTE 无可用构建源（阻塞项）

`gt_trunk` 源码在 49 上构建缺符号（`kQuantRiskCtrlManager` 等），导致部署版二进制与源码树不对齐，`FTE_NETCARD_TEST` 相关改动、以及任何 FTE 侧优化都无法重编验证。
处置前提：**先对齐部署版对应的 SVN 修订号再重建**，否则 §1 的出路 (2) 无法落地。

## 4. 可复用判据

- 「宏开着」要分市场/分支逐个核，不能因为 CMakeLists 里有一行 `add_definitions` 就认为全仓生效。
- 观测手段本身要先验口径（组播 vs 单播/TCP），口径错了会把「组件没收」与「抓法不对」混为一谈——与四步验证顺序（开关在对端？进程读到？机制变了？收益多大？）同源：**先证伪观测，再解释现象**。
- 任何「重编即可修复」的结论，必须回答「重编后这个宏在本用例真的会生效吗」。
