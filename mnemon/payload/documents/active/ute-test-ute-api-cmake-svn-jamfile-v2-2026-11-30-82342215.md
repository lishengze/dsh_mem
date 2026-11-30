---
id: "82342215-ab6e-48e8-b9c1-89db2bf72ef4"
title: "UTE 直连块 TEST_UTE_API 开关收尾：宏只进本地 CMake、SVN 版本化构建文件是 Jamfile.v2（2026-11-30）"
description: "gw_api_boost/ute_api 加 -DTEST_UTE_API 后的本地编译验证证据、SVN 侧不对称（CMakeLists.txt 未版本化、Jamfile.v2 无该宏）导致的提交红线、用户决策（CMake 仅本地、改动全量提交远程 git）、git 提交 4a625a794/7f1653593 与三仓 0/0 同步结论。"
status: "active"
created_at: "2026-11-30T06:18:23.978Z"
updated_at: "2026-11-30T06:18:23.978Z"
content_hash: "23c4aa4d10a4cc1803ed74ca6317e992cf4e2c199034b6bd34d9962427c41390"
source_paths:
  - "DYS-FRAMEWORK/api/gw_api_boost/ute_api/CMakeLists.txt"
  - "DYS-FRAMEWORK/api/gw_api_boost/api/src/agw_client_impl.cpp"
  - "DYS-FRAMEWORK/api/gw_api_boost/ute_api/Jamfile.v2"
  - "DYS-FRAMEWORK/api/gw_api_no_boost/ute_api/Jamfile.v2"
  - "work_log/20261130.md"
  - "task/review/daily_2026-11-28_report.md"
session_ids:
  - "0b0de170-b672-4df9-9ebf-74cadc019130"
memory_body_ids:
  []
---

# TEST_UTE_API 开关的构建口径收尾（2026-11-30）

承前：`752247ff-59f6-4db8-8104-ca5f92d4c9db` 记录了 `agw_client_impl.cpp` 相对线上 SVN r88502
只多 4 行 `#ifdef TEST_UTE_API` 守卫、且 boost 树当时未定义该宏的审计结论。本文只记该审计之后的
**处置与验证**：本地补宏、SVN 侧不对称风险、用户决策与 git 落地结果。

工作副本 `/mnt/work/gt_trunk/DYS-FRAMEWORK`；`svn` 命令须在 `docker exec otc` 容器内执行。

## 1. 处置：boost 树本地补宏（仅本地）

`DYS-FRAMEWORK/api/gw_api_boost/ute_api/CMakeLists.txt` 第 101 行（`add_library` 在 177 行之前，
且不在任何 `if()` 分支内）新增：

```cmake
add_definitions(-DTEST_UTE_API)
```

作用域正确的依据：`agw_client_impl.cpp` 正是由该 target 的
`file(GLOB_RECURSE SRC_FILES "${FRAME_API_BOOST_DIR}/api/src/*.cpp" ...)` 收进来编的。

## 2. 本地验证证据（三条）

| 检查 | 结果 |
|---|---|
| 宏是否进编译命令 | `gw_api_boost/ute_api/build/CMakeFiles/agw_ute_api.dir/flags.make` 含 `-DTEST_UTE_API` |
| 重编 | 容器内 `cmake ..` rc=0、`make -j8` rc=0，`libagw_ute_api.so` 已重链 |
| 直连块是否真编入 | 新库 `strings` 命中 `API connect initializing`、`Start connect to UTE` 各 1 次 |

## 3. SVN 侧的不对称（关键风险）

| 文件 | git | SVN |
|---|---|---|
| `gw_api_boost/ute_api/CMakeLists.txt`（加宏处） | 跟踪 | **`?` 未版本化** |
| `gw_api_boost/api/src/agw_client_impl.cpp`（4 行守卫） | 跟踪 | 版本化，`M` |
| `ute_api/Jamfile.v2`（两树，官方 b2 构建） | — | 干净，**只定义** `BOOST_ASIO_DISABLE_STD_CHRONO` / `UTE_API_CODE` / `AGW_UTE_API`（no_boost 另加 `ASIO_STANDALONE`、`ASIO_HEADER_ONLY`、`NO_BOOST`），**无 `TEST_UTE_API`** |

`ute_api` 目录下 SVN 版本化的文件只有 `Jamfile.v2`、`agw_ute_api_demo/`、`so_exec_entry.S`。

**风险**：若把 4 行守卫提交到 SVN，宏只存在于未版本化的 CMakeLists → 任何人用 SVN 里的
`Jamfile.v2` 编 boost/no_boost 的 ute_api 时 `TEST_UTE_API` 未定义 → 直连块被整块编掉，
复现 2026-11-12 的 P0 故障（`ute_client_.Connect()` 不被调用、等不到 `LogOnAns`、UTE 侧无连接日志），
而线上 r88496 本来是无条件保留该块的。

**红线**：这 4 行守卫暂不提交 SVN。真要提交须二选一：① 撤掉守卫（与线上 r88502 一致）；
② 先给两树版本化的 `Jamfile.v2` 补 `<define>TEST_UTE_API</define>` 再提交。

## 4. 用户决策与落地

- 决策：`ute_api/CMakeLists.txt` **只是本地测试用，暂不提交 SVN**；当前修改**全部提交到远程 git**。
- git 提交（`github.com:lishengze/server_5.git`，`trunk`）：
  - `4a625a794` — `agw_client_impl.cpp`（+4 行守卫）、`ute_api/CMakeLists.txt`（+1 行宏）、
    补 `task/review/daily_2026-11-28_report.md`（84 行，补齐后复盘门禁才通过）；
  - `7f1653593` — `work_log/20261130.md`（记录提交范围、SVN 红线、三仓同步决策）。
- 三仓状态：`gt_trunk`(trunk)、`gt_svn`(svn_remote)、`gt_sit`(svn_sit) 均与上游 `0 0`、工作树干净。
- **gt_svn / gt_sit 故意不同步**：实测两仓对应文件是「无守卫 + 无宏」的自洽状态；只把守卫同步过去
  而不带宏，会让两仓的直连块被编掉 —— 制造故障，因此不能只同步一半。

## 5. 复验清单

1. 容器内重编 boost / no_boost 两树 `ute_api`；
2. `strings <so> | grep -c "Start connect to UTE"` 应为 1；
3. **跑测试前先把新 `.so` 部署到 `run_trunk` 对应目录**，否则用的是 11-26 旧库（旧库本就带直连块，
   看不出差异）；
4. 用 no_boost 库跑 GW 用例，基线 5/5。

## 6. 遗留

- 守卫与宏目前是「git 有、SVN 无」的分叉状态；宏名 `TEST_UTE_API` 语义含糊（本应是测试/性能探针开关，
  被用来表达「是否支持直连」），若要长期保留建议改名为 `UTE_DIRECT_CONNECT` 并在两树 CMake 显式声明。
- 门禁非阻塞提醒：`task_rule.md:510` 引用了不存在的 `pin3.py`（文档引用真实性问题）。
