---
id: "3b0bf2d5-0425-4b8f-ae8b-28783373f81b"
title: "pack_for_src 共享内存通道交付包审计（2026-12-01）：最新性/字节契约/可编译均通过，但包不自包含、无 README、无门禁覆盖"
description: "pack_for_src 交付包审计结论：11 文件与 FTE 同步性（9 个逐字节相同、1 处刻意适配、1 处注释落后）、ABI 实测 124/114/108 与基线一致、只给包目录 -I 编译失败暴露缺 4 个依赖头、无 README、无构建/ABI 门禁覆盖、双包重复风险与 P0/P1/P2 处理顺序。"
status: "active"
created_at: "2026-12-01T03:10:34.023Z"
updated_at: "2026-12-01T03:10:34.023Z"
content_hash: "6533c484fa9f646150e97aa071c73c49ecc930d6b847c37c314ef551bae13d3e"
source_paths:
  - "test/share_test/pack_for_src"
  - "test/share_test/pack_for_src_upgrade"
  - "test/share_test/CMakeLists.txt"
  - "test/share_test/share_util"
  - "test/share_test/pack_for_src_upgrade/sync_from_fte.sh"
  - "DYS-FRAMEWORK/fte/fte/include/share_communication/share_comm_external_message.h"
  - "DYS-FRAMEWORK/fte/fte/src/share_communication/ute_message_manager.cpp"
  - "DYS-FRAMEWORK/fte/test_all/check_wire_abi.sh"
session_ids:
  - "868cecde-fc2d-4219-a5eb-d543cf76b3ea"
memory_body_ids:
  []
---

# pack_for_src 交付包审计（2026-12-01）

对象：`test/share_test/pack_for_src/`（11 个文件 = 7 `.h` + 4 `.cpp`），定位是「能给外部测试人员/客户**脱离 FTE 主体独立编译**的 `share_communication` 源码快照」。
方法：逐一 diff 包 vs FTE 源 + 包目录单独编译 ABI 探针 + 只给 `-Ipack_for_src` 试编译 + 查门禁覆盖。
结论一句话：**功能与布局都是当前最新且正确的，但作为交付包不完整，有 3 个必修问题。**

前序/相关 Managed Documents：`98683cb9-f567-47ff-b952-2ebc8a769a36`（test/share_test 套件升级与目录分工）、`8c2e87c5-a86e-4234-8edc-0d0c551f6b64`（policy_id 改扩展字段后 106/108 判定）、`85c276bd-e6a0-4cd2-956a-139ae6487dfa`（方案Q 提交清单）。

## 1. 最新性：11 文件逐一核对（9 个逐字节相同）

包内 11 个文件全部能在 `DYS-FRAMEWORK/fte/fte/{include,src}/share_communication/` 找到对应源。仅 2 处差异，性质不同：

| 文件 | 差异 | 性质 |
|---|---|---|
| `ute_message_manager.h` | `#include "ute_singleton.h"` → `"singleton.h"` | **刻意适配**，非漂移 |
| `share_comm_external_message.h` | 1 行注释落后 | **建议修**，代码零差异 |

- `ute_message_manager.h` 的替换由 `test/share_test/pack_for_src_upgrade/sync_from_fte.sh` 第 2.1 节显式执行并打印 `[适配]` 日志；`test/share_test/share_util/singleton.h`（只提供宏占位，UTE 侧单例不参与客户端逻辑）确实存在。原因：FTE 的 `ute_singleton.h` 实现依赖主体工程 `global_obj`，测试套件没有。
- 注释差异：`376848f4b`（2026-11-20 解冲突）把「与 `message::TradeOrderReqLayout` 逐字节同构」改成「与 message 侧完整业务体（`TradeOrderUser`+`TradeOrderInfo`，108 字节）逐字节同构」。包里仍写旧名 `message::TradeOrderReqLayout`——该名字现已不存在，会误导客户。
- 另两个 11-20 提交过的 `.cpp`（`lock_file_manager.cpp`、`ute_message_manager.cpp`）经查只是 **文件权限 100644→100755**，无内容变化。
- 行尾一致：`share_comm_external_message.h` 源与包**都是 CRLF**（各 454 个 CR），未出现 LF/CRLF 互相覆盖的隐患。
- 判据经验：比 mtime 会被误导（源 `11-20 15:22` vs 包 `11-19 09:24`，实际只差 1 行注释）；**应比 `diff`（忽略 `\r` 与行尾）而不是比时间戳**。

## 2. 字节契约：用包内头文件编译探针，与 FTE 基线逐项一致

| 指标 | pack 实测 | FTE 基线（`check_wire_abi.sh` 全 PASS） |
|---|--:|--:|
| `sizeof(TradeOrderUser)` | 70 | 70 |
| `sizeof(TradeOrderInfo)` | 38 | 38 |
| `offsetof(TradeOrderInfo, policy_id)` | 36 | 36 |
| `offsetof(TradeOrderReq, ulStrategyKey)` | 0 | 0 |
| `offsetof(TradeOrderReq, trade_order_user)` | 8 | 8 |
| `offsetof(TradeOrderReq, trade_order_info)` | 78 | 78 |
| `sizeof(TradeOrderReq)` | 124 | 124 |
| `kShmOrderReqBodyOff / Min / Len` | 8 / 108 / 116 | 8 / 108 / 116 |
| `policy_id` 绝对偏移 | 114 | 114 |

说明 key 前置、`policy_id` 扩展字段、尾部补齐 8 字节三件事在包里都到位，服务端零拷贝强转前提成立；包内还带 v4 关系式静态断言（不写死魔数）与回报缓冲上限断言。

## 3. 可编译性：本身能编，但**脱离 share_util 就编不过**

- 4 个 `.cpp` 逐个 `g++ -std=c++11 -c`：4/4 通过。
- 整套 share_test（cmake + make）：0 error，`client_strategy`、`so_server_ute` 均产出。

但包内代码依赖 4 个**包里没有的外部头**：

| 依赖头 | 实际位置 |
|---|---|
| `logger.h` | `test/share_test/share_util/logger.h` |
| `singleton.h` | `test/share_test/share_util/singleton.h` |
| `bits.h` | `test/share_test/share_util/include/bits.h` |
| `spin_lock.h` | `test/share_test/share_util/include/spin_lock.h` |

只给 `-Ipack_for_src` 的实测：`lock_file_manager.h:12:20: fatal error: logger.h: No such file or directory`。
根因：`pack_for_src` 是「相对整个 share_test 目录」自包含，不是「单独交付给客户」自包含。

## 4. 三个必修问题

1. **P0 包不自包含**：客户只拿这 11 个文件直接编译不过，而包里没有任何说明要去 `share_util` 拷那 4 个头。修法：把 4 个头一并入包，或提供 `copy_deps.sh`。
2. **P0 无任何说明文件**：`pack_for_src` 内除源码空无一物（无 README、无版本标记、无编译命令）。客户无法判断是 v3 还是 v4 布局（key 前置 / 124 字节）、对应哪版 FTE（旧包是 104 字节布局，混用会静默错位）、编译参数（`-std=c++11 -pthread`）。
3. **P1 无门禁覆盖**：`test/share_test/CMakeLists.txt:37-38` 的 `SHARE_COMM_INCLUDE_DIR`/`SHARE_COMM_SRC_DIR` 指向 **`pack_for_src_upgrade`**；`DYS-FRAMEWORK/fte/test_all/check_wire_abi.sh` 指向 **FTE 源目录**。两处都不覆盖 `pack_for_src` → 它目前「既不参与构建也不参与 ABI 校验」，今天能对齐纯属维护自觉。
4. **P2 双包重复**：`pack_for_src` 与 `pack_for_src_upgrade` 内容完全相同（后者只多 `sync_from_fte.sh` 与 `sysc_share_comm_src.sh`），存在「改一份忘另一份」的天然风险。建议由脚本生成 + `diff -r` 一致性校验。

处理顺序：P0 补依赖头与 4 个 `.h` → P0 写 README（布局表 124/114/108、对应 FTE 版本、编译命令、依赖清单、「必须与 FTE 同批升级」警告）→ P1 重跑 `./pack_for_src_upgrade/sync_from_fte.sh --src` 同步那行注释 → P2 在 `check_wire_abi.sh` 里对包目录也跑探针 → P2 消除双包重复。

## 5. 可复用的审计套路

交付包类问题按四维体检，每维都要有实测而非推断：**最新性（diff 而非 mtime）→ 字节契约（用包内头文件编探针，与 FTE 基线对表）→ 可编译性（只给包目录当 include path 试编译，暴露「伪自包含」）→ 可交付性（依赖清单/说明文件/门禁覆盖/重复副本）**。其中「只给包目录 `-I` 试编译」是最有效的一步：它一步就把「相对整个仓库自包含」和「真自包含」区分开。
