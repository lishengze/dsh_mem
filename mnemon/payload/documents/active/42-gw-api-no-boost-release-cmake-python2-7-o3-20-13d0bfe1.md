---
id: "13d0bfe1-ef8c-4822-976d-50bef9f07ca2"
title: "42 号机 gw_api_no_boost Release 完整构建（CMake）：前置补齐、无 python2.7 绕行与 -O3 被剥离的根因（2026-12-13）"
description: "在 x86 的 42 号机上用 CMake 完整构建 gw_api_no_boost Release 库的可复用流程：4 项缺失前置的补法、42 无 python2.7 时代码生成的绕行（复用 49 生成物 + 必须补跑 inject_perf_fields.py）、CMake 注释符与 add_custom_target 的陷阱、ute_api/CMakeLists.txt:31-34 刻意剥离 -O3/-O2/-DNDEBUG 导致 Release≠优化 的根因，以及 boost 4085ns 优于 no_boost 5479~5583ns 的实测与决策建议。"
status: "active"
created_at: "2026-12-13T12:50:49.516Z"
updated_at: "2026-12-13T12:50:49.516Z"
content_hash: "a5662ab5474bf9a4ca0f88e2029f402deff3a68e603d7d38a94e2b6614bb8338"
source_paths:
  - "svn_work/qfii/QFII-14_42上Release完整构建no_boost_20261213.md"
  - "DYS-FRAMEWORK/api/gw_api_no_boost/ute_api/CMakeLists.txt"
  - "DYS-FRAMEWORK/gw_external_msg/V2/CMakeLists.txt"
  - "DYS-FRAMEWORK/api/gw_api_boost/ute_mock_client/src/perf_runner.cpp"
session_ids:
  - "0de8a6c0-2ae9-42d3-8a82-6df2586b0a46"
memory_body_ids:
  []
---

# 42 号机 gw_api_no_boost Release 完整构建（CMake）

日期：2026-12-13 ｜ 结论：**Release 全量构建在 42 上已成功，但 no_boost 仍慢于 boost；原因是该工程 CMake 刻意剥离优化标志。**

## 1. 结论速览

| 项 | 结果 |
|---|---|
| 42 上 CMake Release 完整构建（msg_proto / agw_external_msg / agw_ute_api_no_boost） | ✅ 成功，19 个源文件（18 api + 4 fte，去重后 19） |
| no_boost 实测 P50（`taskset -c 4-7`，3 次） | **5479 / 5583 / 5583 ns** |
| boost + 142 网络配置 | **4085 ns**（当前可复现最优） |
| 142 号记录的 3613 ns | 未复现；**推论出自 b2/Jamroot 构建路径，而非 CMake 路径** |

## 2. 为什么必须在 42 上自建

- 42 是 x86，49 是 aarch64；49 的 `api/gw_api_no_boost/build/` 产物是 **x86-64 且 Debug**，跨机跨架构都不可直接使用（复用会导致 `跳过不兼容的 .so` 一类误导性链接错误）。
- 正确做法：在 42 上从源码走 CMake 完整构建 Release。

## 3. 前置补齐 4 项（缺一即配置失败）

| # | 缺什么 | 怎么补 |
|:-:|---|---|
| 1 | `ute_api/` 目录（打包漏了） | 从 49 补打包 |
| 2 | `work_atp/lib`、`work_atp/gw_framework/gw_fw/lib` | `mkdir -p`（仅供 CMake 存在性检查，实际由 `add_subdirectory` 自编） |
| 3 | `boost-1-62_gcc-4-8-5_static_hidden` | 软链到 `/home/lsz/work_repo/work_lib/boost_1_62_0_out/stage/lib`（原先建的是空目录，链接时报缺 `-lboost_system`） |
| 4 | `gw_external_msg/V2/buildmsg/agw_external.xml` | 从 49 补；**打包时 `--exclude='build*'` 会误排除 `buildmsg/`** |

补齐后 `cmake` 输出 `-- Configuring done / -- Generating done`。

## 4. 42 无 python2.7：跳过代码生成

`msg_proto` 代码生成器依赖 UCS4 的 `libpython2.7`（42 上无 python2），`make` 会在
`messages_agw_external.h` 处报 `error while loading shared libraries: libpython2.7.so.1.0`。

绕行方案：

1. 复用 49 已生成的 `messages_agw_external.cpp/h`（纯 C++ 源码，架构无关）；
2. 在 `gw_external_msg/V2/CMakeLists.txt` 中注释掉 `add_custom_command`（生成命令）；
3. 把生成物放到 `build_rel/gw_external_msg_V2/`（即 `OUTPUT_FILE` 位置）并 touch；
4. **必须手工补跑**
   `python3 DYS-FRAMEWORK/gw_external_msg/V2/inject_perf_fields.py <include>/messages_agw_external.h`
   —— 它负责注入 `api_arrive_time_ns` / `api_leave_after_send_ns` 等打点字段；漏跑会导致
   `perf_runner.cpp:317-318` 报 `has no member named 'api_arrive_time_ns'`。

## 5. 构建成功证据

```
[ 21%] Built target msg_proto
[ 37%] Built target agw_external_msg
[100%] Built target agw_ute_api_no_boost
```

`AMI/lib64/libboost_system.so` 的 `跳过不兼容的 -lboost_system` 只是警告，实际用的是软链的正确 boost。

## 6. 根因：CMake 路径刻意剥离优化标志

`DYS-FRAMEWORK/api/gw_api_no_boost/ute_api/CMakeLists.txt:31-34`：

```cmake
string(REPLACE "-O3" "" CMAKE_CXX_FLAGS_RELEASE "...")
string(REPLACE "-O2" "" CMAKE_CXX_FLAGS_RELEASE "...")
string(REPLACE "-DNDEBUG" "" CMAKE_CXX_FLAGS_RELEASE "...")
```

后果：

- `-DCMAKE_BUILD_TYPE=Release` 的产物**没有 -O3**，`objdump | grep ymm` = **0**（无向量化）；
- 追加 `-DCMAKE_CXX_FLAGS="-O3"` 也会被后续 `string(REPLACE)` 清掉；
- **Release ≠ 优化**，这解释了 no_boost Release 产物仍慢，也解释了 142 的 3613 ns 为何在 CMake 路径复现不出来（大概率出自 b2/Jamroot 路径，两条路径优化参数不同）。

## 7. 本轮踩的 7 个坑

1. 跨架构复用 49 产物（aarch64→x86 不可用，且是 Debug）；
2. `--exclude='build*'` 误排 `buildmsg/`，缺 `agw_external.xml`；
3. CMake 存在性检查需要真实存在的目录，故必须 `mkdir -p` 空目录；
4. 42 无 python2.7 → 跳过生成后**必须补跑 `inject_perf_fields.py`**；
5. **CMake 注释符是 `#` 不是 `//`**（用错直接配置失败）；
6. 注释 `add_custom_target` 会导致 `CMake Generate step failed`（属 target 依赖，每次必执行）——只注释 `add_custom_command` 即可；
7. `CMakeLists` 刻意剥离 `-O3` —— Release 构建不等于优化构建。

## 8. 决策与下一步

- 生产与对比建议统一用 **boost + 142 网络配置 = 4085 ns**：稳定、可复现、且实测快于 no_boost。
- 若要追 3613 ns，需改走 **b2 / Jamroot** 路径，但 42 上尚未确认 b2 工具链可用，工作量未知。

## 9. 相关材料

- 同任务在体系仓的正式记录：`svn_work/qfii/QFII-14_42上Release完整构建no_boost_20261213.md`（132 行，已推送）。
- 前序 no_boost 客户端侧结论（`-DNO_BOOST_CLIENT` 宏、49 产物是 x86+Debug、实测 5680 ns）见文档 `e0cb7742-ebf3-46b1-a8e8-1e785e12d83c`；其中"无法手工重建 Release .so"的判断已被本轮推翻——在 42 上按本文流程可以完整重建。
- 关键源文件：`DYS-FRAMEWORK/api/gw_api_no_boost/ute_api/CMakeLists.txt`、`DYS-FRAMEWORK/gw_external_msg/V2/CMakeLists.txt`、`DYS-FRAMEWORK/api/gw_api_boost/ute_mock_client/src/perf_runner.cpp`。
