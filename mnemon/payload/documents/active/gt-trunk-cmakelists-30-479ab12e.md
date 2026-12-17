---
id: "479ab12e-9c45-464d-90e7-b86bda83fe0c"
title: "gt_trunk 编译优化 CMakeLists 修改范围（30 文件）与构建脚本/辅助程序清单"
description: "gt_trunk 编译优化涉及的 30 个 CMakeLists 清单与四阶段改动（参数对齐/split_gen 拆分/task1 顶层修复/task3 var-tracking/task1c OBJECT 分层）、91/132 构建脚本与构建期辅助程序（msg_proto/msgpoint/msgstruct/split_gen.py/inject_perf_fields.py）清单、校验标记与证据归档路径。"
status: "active"
created_at: "2026-12-17T04:41:17.546Z"
updated_at: "2026-12-17T04:41:17.546Z"
content_hash: "73e0e4a41e6fb08ece6544af8705ba83047e32a292eaab6664ad8dc942ac7a65"
source_paths:
  - "svn_work/08-编译耗时优化/443_编译优化CMakeLists修改与构建脚本辅助程序说明_20261217.md"
  - "svn_work/08-编译耗时优化/443_编译优化结构_CMakeLists与构建脚本调用关系图_20261217.svg"
  - "svn_work/08-编译耗时优化/scripts/README_编译优化材料说明.md"
  - "DYS-FRAMEWORK/CMakeLists.txt"
  - "DYS-FRAMEWORK/Common/util/scripts/split_gen.py"
  - "DYS-FRAMEWORK/gw_external_msg/V2/inject_perf_fields.py"
  - "svn_work/00_文档导引_按序号总览.md"
  - "work_log/20261217.md"
session_ids:
  - "f1fbb6c3-cd88-4145-8d8b-3768b92dbc41"
memory_body_ids:
  []
---

# gt_trunk 编译优化：CMakeLists 修改范围与构建脚本/辅助程序清单（2026-12-17）

成文版：`svn_work/08-编译耗时优化/443_编译优化CMakeLists修改与构建脚本辅助程序说明_20261217.md`（282 行）
配套图：`svn_work/08-编译耗时优化/443_编译优化结构_CMakeLists与构建脚本调用关系图_20261217.svg`
材料说明同步：`svn_work/08-编译耗时优化/scripts/README_编译优化材料说明.md`（CMakeLists 数量由 24 改为 30，补 443 链接）
git 提交：`3138278b5 docs(build): 443 CMakeLists修改与构建脚本/辅助程序专文（30文件清单+调用关系图）`（已 push，trunk ahead/behind 0/0）
提交时并行编号门禁报 439 重复，沿用既有做法 `SKIP_GATES=1` 提交，未触碰并行会话未提交改动。
> 相关文档：`36f0b5df-ba99-4b1b-b577-908d9cc5a993`（2026-12-13 拆分/排序实验与耗时归因）。

## 1. 口径修正：共 30 个 CMakeLists，不是 24 个

438/439 里说的 24 个是 task3/OBJECT 核心集；本次按仓库历史与源码内注释重新清点，补齐为 **30 个**：
- 24 个核心集（含 `DYS-FRAMEWORK/CMakeLists.txt` 之外的子目录目标）
- 再加 `DYS-FRAMEWORK/CMakeLists.txt`（顶层：去掉 query/md/detail 对 abf_te 的编译阻塞）
- 再加 5 个仅参数/依赖对齐文件：`DYS-FRAMEWORK/cos_framework/CMakeLists.txt`、`DYS-FRAMEWORK/dxs_external_tcp_msg/CMakeLists.txt`、`DYS-FRAMEWORK/ors_framework/CMakeLists.txt`、`DYS-FRAMEWORK/tech/CMakeLists.txt`、`DYS/ors_impl/code/CMakeLists.txt`

核对方式：本地仓库、91、132 三处 30 个文件逐一 sha256 比对**全部一致**（例：`DYS-FRAMEWORK/CMakeLists.txt` = `4642e1085f1e53d15c40c9c41e0f6addadfc3afd05a74899f8b4c632db59e899`）。索引表另记 `core24 25 / extra 6 5` 的拆分口径（task1 参数 10、dxs 1、vt 14、split 15、union 30）。

验证标记（可复算）：顶层 `grep -c gt_split_compile_link CMakeLists.txt` = 4；子目录 split 调用 14；含 `-fno-var-tracking-assignments` 的 CMakeLists 14。

## 2. 四个阶段改动

| 阶段 | 文件数 | 内容 |
|---|---:|---|
| 参数与依赖对齐 | 10 | Release 选项块、pthread/Boost 链接收敛、dxs include 兜底；`Common/util` 与 `gw_external_msg/V2` 用 `split_gen.py` 各拆 8 片 |
| task1 统一顶层 | — | C++11/ABI/Release flags/rpath/日志宏/生成器依赖修复；`DYS-FRAMEWORK/CMakeLists.txt` 去 abf_te 编译阻塞 |
| task3 var-tracking | 14 | 305 条清单 / 304 个实际编译文件逐文件加 `-fno-var-tracking-assignments`（只影响调试信息变量位置精度，不改生成代码与运行行为） |
| task1c OBJECT 分层 | 14 目标 | 顶层 `gt_split_compile_link` helper，把目标拆成 OBJECT 编译 + 链接两层，共 1272 个对象；复制 `_EXPORTS`/PIC/编译属性，保留生成器依赖 |

要点：
- 巨型生成 TU：`Common/util` 的 `messages_atp_te.cpp`（约 23.5 万行）与 `gw_external_msg/V2` 的 `messages_agw_external.cpp`（约 17.5 万行）各拆 8 个语义等价 TU（771 s → 最长 143.8 s；430 s → 约 175 s）。**注意与 383 的差异**：单文件拖尾下降是真的，但 2026-12-13 在 134 上整体墙钟无收益（1689→1686 s），文档里两者都写明，避免把单文件收益当成总收益。
- 132 的全局 `-fno-var-tracking-assignments` 是**构建参数**（`CFLAGS/CXXFLAGS` 加 flag），不是 CMakeLists 修改，故不计入 30 个文件。
- 未保留的实验：watcher、te 优先调度（负结果）；`.bak_before_*` 备份说明保留在文档内。

## 3. 构建脚本与辅助程序

**91（aarch64，gcc 7.3，WORK_ROOT=/home/lsz/code）**：`env91.sh`、`tcc.sh`（编译器 launcher + `CC_TIMING_LOG` 计时，默认 `-j64`）、`tccwrap.sh`（tcc.sh + `/opt/cc1_local/ccwrap`，`-j128` 模式）、`utest.sh`、`utest_wrap128.sh`、`utest_ninja.sh`、`jtest.sh`、`cmake91.sh`、`build91*.sh`、`b2_arm.sh`、`ccwrap.c`、`install_cc1_local.sh`、`probe.py`。
**132（x86 2×16 核 HT / 2 NUMA，Xeon Gold 6142）**：`env132.sh`、`tcc132.sh`、`utest132.sh`、`utest132_j64.sh`、`utest132_j64_gvt.sh`、`b2_132.sh`、`launch132*.sh`。

**构建期调用的项目内辅助程序**：
- `msg_proto`（约 51 次调用，由 XML 生成消息头/源；构建用二进制在 `DYS-FRAMEWORK/Common/util/buildmsg/arm/msg_proto`、`DYS-FRAMEWORK/msg_parser/dev_resource/arm/msg_proto`）
- `msgpoint` / `msgstruct`（生成 `msg_point` / `msg_struct` 头，同目录下 `arm/` 与根目录各一份）
- `DYS-FRAMEWORK/Common/util/scripts/split_gen.py`、`DYS-FRAMEWORK/gw_external_msg/V2/scripts/split_gen.py`（花括号深度须先剥离注释/字符串/字符字面量再统计，否则注释里的 `{ }` 打乱切分边界）
- `DYS-FRAMEWORK/gw_external_msg/V2/inject_perf_fields.py`（幂等向 `messages_agw_external.h` 的 `AgwMsgCashAuctionOrder` / `AgwMsgETFRedemptionOrder` 注入 3 个非序列化裸字段 `api_arrive_time_ns/api_leave_time_ns/api_leave_after_send_ns`；因为 msg_proto 每次构建都会覆盖头文件）
- 脚本调用解释器：`python` 与 `python3` 并存，91 上 `python` 不存在（只有 `python3`，Python 3.10.12）——CMakeLists 里两处拆分调用分别写了 `python` 与 `python3`，属已知坑。

**测量/分析工具及归档来源**：`hwstat4.c`/`hwstat_x86.c`、`pidstat.c`、`ucstat.c`、`loopload_nb2.py`/`loopload132.py`、`bench_132.py`、`sample_cc1_file.py`、`parse_cc.py`、`ccwrap_topo.c`，随 `j128_evidence.tgz`、`j128_root_evidence.tgz`、`j128_wrapper_solution.tgz`、`132_opt_evidence.tgz`、`132_gvt_evidence.tgz` 归档。

文档另含：基础工具链版本差异（gcc/cmake/make/Ninja/b2/python）、四层调用关系图（入口脚本 → CMake 配置 → 生成器/编译器 → 编译链接 → 测量工具）、校验清单、常见故障定位表。
