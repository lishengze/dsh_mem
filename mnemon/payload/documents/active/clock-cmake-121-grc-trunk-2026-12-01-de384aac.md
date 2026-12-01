---
id: "de384aac-d306-428c-ad9b-a20a5abdf15f"
title: "CLOCK 时间片组件 CMake 移植进展与 121 环境缺口（grc_trunk，2026-12-01）"
description: "grc_trunk 下 CLOCK 组件从 b2(Jamfile) 移植到 CMake 的实施记录：configure 已通过（85 个 CPP）、三个环境坑的修法、以及仓内源码比 121 安装库新导致的 66 处编译错误与三条版本统一路线（待用户决策）。"
status: "active"
created_at: "2026-12-01T04:42:34.577Z"
updated_at: "2026-12-01T04:42:34.577Z"
content_hash: "5406045252c4cbf9e15ee9583f572139f90ae3a7f2179d4dadb1d0267080a3d8"
source_paths:
  - "DYS/biz_impl/application/clock/CMakeLists.txt"
  - "DYS-FRAMEWORK/urc/CMakeLists.txt"
  - "DYS-FRAMEWORK/grc_framework/include/messages"
  - "svn_work/07-URC组件专题/261_CLOCK时间片组件_架构与数据流转_20261201.md"
session_ids:
  - "d331c2dd-73ac-45b3-8390-ee43cbb01926"
memory_body_ids:
  []
---

# CLOCK 组件 CMake 移植进展与环境缺口（2026-12-01）

> 本轮产出两块：① 学习文档 `svn_work/07-URC组件专题/261_CLOCK时间片组件_架构与数据流转_20261201.md`（267 行，架构/节拍/启动模式/订阅链/主备，另含时序图与部署命令，此处不复述）；② 本文记录的**移植过程知识**——它跨项目复用（grc_trunk 里其余 b2 组件都要走同一套迁移路径）。

## 1. 移植基准与产物

- 基准模板：`DYS-FRAMEWORK/urc/CMakeLists.txt`（URC 先前已完成 Jamroot+Jamfile.v2 → CMake 的平移，2026-11-24）。CLOCK 逐条对齐它的结构：独立编译 / 父目录编译双分支、头目录存在性 `FATAL_ERROR` 校验、库目录校验、源文件 glob、按目录统计 CPP 数量并回传 `BUILD_SUM_COUNT`、install 到 `$ATP_RES_ROOT/<comp>/{bin,cfg}`。
- 新产物：`DYS/biz_impl/application/clock/CMakeLists.txt`（约 170 行），带两个开关：
  - `CLOCK_LINK_ABF_GRC`：链接预编译 `libabf_grc.so`；
  - `CLOCK_BUILD_GRC_FW`：把仓内 `DYS-FRAMEWORK/grc_framework/src` 源码直接编进来。
- 现状：**configure 通过**，`CLOCK 源文件数: 85（含 grc_framework: ON）`，生成目录 `DYS/biz_impl/application/clock/build_test`。

## 2. 三个环境坑（121 机器，均已实测修掉）

1. **gcc≥11 分支走错库根**：`urc/CMakeLists.txt` 里 `CMAKE_CXX_COMPILER_VERSION > 11` 时用 `$ENV{GTHT_WORK_DEV}/include|lib`，但 121 上 `GTHT_WORK_DEV` **为空** → 展开成 `/include/ami`，报 `INCLUDE HEADER DIR: /include/ami DOES NOT EXIST`。
   修法：把条件改为「gcc≥11 **且** `GTHT_WORK_DEV` 非空」，否则回落 `AMI_RES_ROOT` 布局。
   121 实际布局（`AMI_RES_ROOT=/root/soft/AMI20251016_arm/ami_install_package/install_package`）：头在 `include/`、`include/ami`，lib 在 `lib64/`；**没有** `include/boost_1_62_0`、`lib/boost_1_62_0` 这两层（旧脚本假设会落空）。
2. **缺 `msg_proto/include`**：`grc_framework/include/messages/*.h` 与 `tech/include/load_data.h` 都直接 `#include "message.h"` / `"string_util.h"`，这两个头实际在 `$ATP_RES_ROOT/msg_proto/include/`（实测路径 `.../msg_proto/include/message.h`、`.../msg_proto/include/string_util.h`）。不补则报 `message.h：没有那个文件或目录`。
3. **`visitor.h` 缺 `<vector>`**：`$ATP_RES_ROOT/msg_proto/include/visitor.h` 用 `std::vector` 未包含头（安装版头文件本身不干净）。兜底用编译器开关 `-include vector`，不改第三方头。

另外 confirmed 缺失项：**121 上不存在 `libabf_grc.so`**（`find` 结果为空），所以 `CLOCK_LINK_ABF_GRC` 路线在该机器上不可能成立，只能编源码。

## 3. 卡点：仓内源码比 121 安装的头/库新（版本不匹配）

`CLOCK_BUILD_GRC_FW=ON` 后剩 **66 处编译错误**，全部集中在「仓内 `grc_framework` 源码 / messages 头 与 121 上 `ATP_RES_ROOT/{msg_proto,common_grc,tech}` 安装版本不一致」：

| 症状 | 含义 |
|---|---|
| `PktReportGrcSzBjhgQuotaRollBackIns` 没有 `rela_note_no` / `rela_date` / `orig_match_date` | 安装版 `msg_proto` 的报文结构体是旧版 |
| `kSzBjhgBondAmtTransfer` 不是 `InstructionType` 成员 | 同上，枚举缺新值 |
| `abf::util::LogCode` 尚未声明（8 处） | 安装版 `abf_util_grc` 头是旧版 |
| `visitor_registry_` 尚未声明（3 处） | 由 §2.3 缺 `<vector>` 引发的连锁 |

即：**仓内是较新的源码快照，121 上装的是较旧的编译产物**，两者拼不起来。

## 4. 三条路线（已向用户提出，推荐 1，待决策）

| # | 做法 | 代价 | 风险 |
|:-:|---|---|---|
| 1（推荐） | `CLOCK_BUILD_GRC_FW=OFF`，只把 clock 真正用到的少数 grc_framework 源（`messages/*` + `GrcMessageCommonSender`）单独编入，其余全用安装库 | 小 | 需精确确认 clock 的符号子集 |
| 2 | 用仓内 `common_grc/util` + `grc_framework` 全量重建 `libabf_util_grc` / `libabf_grc`，让源码与库自洽 | 大（要连 util 一起编） | 可能与 URC 现网库冲突，需隔离安装目录 |
| 3 | 把 121 的 `ATP_RES_ROOT/{common_grc,tech,msg_proto}/include` 同步成仓内版本 | 中 | 影响面最大，可能把正在跑的 URC 编译搞坏 |

推荐理由：先让 clock 编出来跑通联调，版本统一单独一轮做。

## 5. 决策后的剩余步骤（按序）

1. 编译通过；
2. 部署到 `$ATP_RES_ROOT/biz_impl/bin`；
3. 加 DS 的 CLOCK context 与 URC 侧 `TimeSlice:1` 订阅；
4. 联调验证 URC `CurrentTime` 从 0 变非 0（这是 259 号复盘里「`current_time_` 恒为 0」修复的运行前置——没有时钟源发 800001，修复等于没生效）；
5. 落地「窗口限频」风控规则并压测。

## 6. 可复用判据

- 遇到 `INCLUDE HEADER DIR: /include/xxx DOES NOT EXIST`（路径首段为空）**先查环境变量是否为空**，不要怀疑 CMake 语法。
- 安装版第三方头自身不干净（缺标准头）时，用 `-include <stdheader>` 兜底，别动安装目录。
- 「源码新 / 库旧」的表征是**大量字段与枚举成员缺失**，而非找不到符号或链接错误；出现这种模式直接判定版本不匹配，不要在编译选项上折腾。
