---
id: "6d9a8523-6eb6-4418-a998-87b0a372fbd6"
title: "URC io_service work guard 替代每轮 reset：结构修复、部署与实测（2026-12-01，260 号）"
description: "以 boost::asio::io_service::work 常驻 guard 根治 poll() 自锁 stopped 的改动：diff 要点、生命周期/Stop 顺序的安全性论证、构建环境坑（LD_LIBRARY_PATH→libssh.so.4）、备份与回滚流程、D/E 两场景实测（中位中性、正确性提升）与遗留未提交项。"
status: "active"
created_at: "2026-12-01T04:15:51.142Z"
updated_at: "2026-12-01T04:15:51.142Z"
content_hash: "0036785f679862cdac4c96638b5168b036e66b2a97cab11571a5a1ed0d304d7e"
source_paths:
  - "svn_work/07-URC组件专题/260_URC补充优化_work_guard替代每轮reset_部署实测_20261201.md"
  - "DYS-FRAMEWORK/urc/urc/include/TcpManager.h"
  - "DYS-FRAMEWORK/urc/urc/src/tcp_manager.cpp"
session_ids:
  - "5e8d36b8-087a-4b57-aceb-1b42ca204a0d"
memory_body_ids:
  []
---

# URC io_service work guard 替代每轮 reset（2026-12-01，260 号）

成文：`svn_work/07-URC组件专题/260_URC补充优化_work_guard替代每轮reset_部署实测_20261201.md`（142 行），提交 `43c582728`，三仓 `gt_trunk/gt_svn/gt_sit` 均 `0 0`、工作树干净。现象索引同步补「poll 自锁怎么根治」条目。
关联：`dba83d80-57e8-4fd0-bb74-6abcb3c2ff93`（259 号主体：`poll()` 空转置 `stopped_` 缺陷的症状指纹与诊断优先级）、`49ff14ec-815f-4a64-acfe-0ecc04cb9687`（259 号增补：T0–T9 打点地图、D/E 全分位与直方图、按 mark 切窗口径）。

## 1. 改动（2 文件 / +14 −8）

| 文件 | 变更 |
|---|---|
| `DYS-FRAMEWORK/urc/urc/include/TcpManager.h` | +3 行：私有成员新增 `boost::asio::io_service::work IoWork_;` |
| `DYS-FRAMEWORK/urc/urc/src/tcp_manager.cpp` | 构造函数初始化列表加 `IoWork_(IoService_)`（置于 `MsgHandler_` 前）；自旋循环内 `error_code PollEc` 提到循环外复用；`if (IoService_.stopped()) IoService_.reset();` 改为 `if (PollEc) ADK_LOG_WARN_TF(... "io_service poll failed: {1}" ...)` 冷分支观察 |

## 2. 为什么这是结构修复而非再补一次纪律

- boost 语义：`stopped_` 不是错误标记，而是「当前无未完成工作」的正常状态；`poll()/run()/poll_one()/run_one()` 在队列空时都会置位，之后立即返回、不再驱动 reactor → `async_connect`/`async_receive` 完成事件永远投递不到。
- 上一版（259 号）是**每轮空转后补一次 `reset()`**，属逐轮纪律，漏写一处就复发；本版挂常驻 work guard 让 `outstanding_work_` 恒 ≥1，`stopped_` **从不被置位**。
- 安全性论证有三点，缺一不可：
  1. 手动泵（自旋 `poll()`）而非 `run()`，是 work guard 的标准搭配；
  2. 成员声明顺序 `IoService_` 在前、`IoWork_` 在后 → 逆序析构时 guard 先于 service 释放；
  3. `Stop()` 顺序为 `Stopped.exchange(true)` → `IoThread_.join()` → `IoService_.stop()`，`stop()` 只在 join 之后发生，故自旋循环存活期间绝不会看到 stopped，删掉每轮 `stopped()` 检查是安全的。
- 该冷分支正常不可达，保留只为异常时不无声空转（WARN 不改自旋节奏）。

## 3. 部署与回滚

| 项 | 位置 / 值 |
|---|---|
| 备份目录 | 121 机 `~/urc_backup_20261201/`：`tcp_manager.cpp`、`TcpManager.h`、旧二进制 `urc_bin_v3`（md5 `5f1e3d85861f…`） |
| 新二进制 | `build_lsz/DYS-FRAMEWORK/urc/urc`（12:02:04），md5 `008c09ca1c86…` |
| 回滚 | 备份二进制覆盖回去 + `run_scenario.sh` 重启 URC；源码同理 |

**构建环境坑（已复现，判据 116 #6）**：`cmake --build` 首轮报 `libssh.so.4: version 'LIBSSH_4_8_1' not found`，因 shell 里 `LD_LIBRARY_PATH` 指向 AMI 包内旧 `lib64`（`/root/soft/AMI20251016_arm/...`）。解法：`env -u LD_LIBRARY_PATH -u LD_PRELOAD` 后再构建，rc=0。凡在 121 上编 grc_trunk，先剥这两个环境变量。

## 4. 实测结果（干净窗口，按 mark 切窗，n≈60,020）

| 场景 | 旧版端到端 | 新版端到端 | 结论 |
|---|---:|---:|---|
| D（无 instanta） | 21,640 / 21,130 | 21,590 / 21,510（中位 21,550） | +0.8%，中性 |
| E（+instanta） | 17,680 / 17,700 | 17,570 | −0.7%，中性 |

D 分段（两轮中位，均落在旧版 ±4% 内）：T1→T2 7,845、T2→T4 860、T4→T6 5,860、T6→T7 90、T7→T8 615、T8→T9 3,655。
正确性三项：连接 2 条 ESTAB（主/备）、回报匹配 199.99%、样本 60,020+，日志中 `io_service poll failed` **0 次**。
与预期对照：中位中性（每轮省 ~1–3 ns 级别的分支）、T7→T8 与 stopped 无关故不变、P99 差异在噪声内 —— 实测与预期全部吻合。

## 5. 判据与管理要点

- **这类缺陷的两个层次要分清**：症状修复（每轮 `reset()`）能救急但脆弱；结构修复（work guard / `run()+work`）才断根。评审时问「漏写一行会不会复发」。
- 改 I/O 泵类代码后，正确性验证固定三项：**连接数 ESTAB、匹配率 ~199.99%、冷分支 WARN 计数 0**，再看时延。
- 中位中性不等于无价值：本次卖点是**删掉一类静默失效**，时延预算给到 ±1%。

## 6. 遗留项

本地 `/home/lsz/code/work/grc_trunk` 中 `TcpManager.h`、`tcp_manager.cpp` 仍为未提交（`git status` 两个 `M`）；该仓属用户源码仓，未代为 commit/推送，待用户决定。
