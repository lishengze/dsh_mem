---
id: "e0cb7742-ebf3-46b1-a8e8-1e785e12d83c"
title: "GT API no_boost 变体实录：NO_BOOST_CLIENT 宏、x86/aarch64 错配与 Debug 产物导致的性能倒挂（2026-12-13）"
description: "gw_api_no_boost 客户端构建的可复用结论：同一 mock_client 源码加 -DNO_BOOST_CLIENT 即可配 no_boost 库；49 的现成 4 个 .so 是 x86-64 且为 Debug 构建，只能在 42 链接，实测 5680ns 反慢于 boost 版 4085ns；gw_api_no_boost/api/src 源码缺 AgwClient::SendMessage(RootPacket) 实现，无法手工重建 Release .so。"
status: "active"
created_at: "2026-12-13T11:40:52.713Z"
updated_at: "2026-12-13T11:40:52.713Z"
content_hash: "03620d007bc71b1d34e7fb0291228d1878c9f5b8409ba9fd7bbc7eed3aae5a95"
source_paths:
  - "svn_work/qfii/QFII-13_tcp_endpoint优化确认与no_boost编译_20261213.md"
  - "DYS-FRAMEWORK/api/gw_api_boost/ute_mock_client/src/perf_runner.cpp"
  - "DYS-FRAMEWORK/api/gw_api_no_boost/api/src/agw_client.cpp"
  - "DYS-FRAMEWORK/api/gw_api_no_boost/api/include/agw/agw_client.h"
  - "DYS-FRAMEWORK/api/gw_api_no_boost/build/CMakeCache.txt"
session_ids:
  - "4a350ba3-cf19-4be0-8ad6-39b5785ee168"
memory_body_ids:
  []
---

# GT API no_boost 变体实录（2026-12-13）

## 1. 背景与结论速览

目标：确认 tcp_endpoint 优化，并复现 142 号时期记录的 no_boost 性能（3613ns vs boost 3711ns）。本轮把 no_boost 客户端真正构建出来了，但**实测反而更慢**，根因不在代码而在产物形态。

| 版本 | P50 实测 | 结论 |
|---|---|---|
| **boost + 142 网络配置** | **4085 ns** | 当前可复现最优 ✅ |
| no_boost（`-O2` 客户端） | 5582 ~ 5865 ns | 慢 |
| no_boost（`-O3` 客户端） | 5588 ~ 5856 ns | 慢，客户端优化级别不是瓶颈 |
| 142 号记录的 3613 ns | 未复现 | 需 Release 完整构建 |

no_boost 版功能本身正常：`发送失败 0`、`回报匹配 100%`、CPU 绑定生效（`taskset -c 4-7` → CPU 5）。

## 2. 关键发现一：不存在独立的 no_boost 版 mock_client

`gw_api_no_boost/` 下没有 `ute_mock_client` 目录。正确做法是**同一份 `gw_api_boost/ute_mock_client` 源码加宏编译**，证据在 `ute_mock_client/src/perf_runner.cpp:4-12`：

```cpp
// 客户端可同时兼容 boost 版与 no_boost 版 API
//（ExternalMessagePtr 分别是 boost::shared_ptr 与 std::shared_ptr）
#if defined(NO_BOOST_CLIENT)
template <class T, class U>
inline std::shared_ptr<T> msg_dyn_cast(const U& p) { return std::dynamic_pointer_cast<T>(p); }
#else
template <class T, class U>
inline boost::shared_ptr<T> msg_dyn_cast(const U& p) { return boost::dynamic_pointer_cast<T>(p); }
#endif
```

`NO_BOOST_CLIENT` 全仓只出现这一处。**教训：遇到 boost / no_boost 双变体，先 grep 变体宏，不要试图硬拼 ABI。**

## 3. 关键发现二：现成 .so 是 x86-64，必须在 42 上链接

49（hostname 49，本机 `aarch64`）的 `api/gw_api_no_boost/build/` 有 4 个 12-02 构建的现成库：

| 库 | 大小 | 架构 |
|---|---|---|
| `build/api/libagwapi_no_boost.so` | 21 MB | **x86-64** |
| `build/gw_external_msg_V2/libagw_external_msg.so` | 61 MB | **x86-64** |
| `build/msg_parser/libmsg_proto.so` | 2.8 MB | **x86-64** |
| `build/ute_api/libagw_ute_api_no_boost.so` | 28 MB | **x86-64** |

`nm` 确认 `libagw_ute_api_no_boost.so` 含 11 个 `SendMessage` 相关符号（`AgwClientImpl::SendMessage` 四个重载齐备），产物完整，只是**架构是 42 的**。在 49 上链接表现为极具误导性的错误：

```
/usr/bin/ld: 当搜索用于 .../libagw_ute_api_no_boost.so 时跳过不兼容的 -lagw_ute_api_no_boost
/usr/bin/ld: 找不到 -lagw_ute_api_no_boost
```

**教训：链接期报「跳过不兼容的 .so」/「找不到 -lxxx」时，先 `file` 看架构，不要去找符号。**

## 4. 可复用构建配方（在 42 上）

1. 拷 4 个 `.so` 到 42（`scp` 前先 `mkdir` 目标目录；`/tmp/nb_libs`）：
   ```
   libagwapi_no_boost.so / libagw_external_msg.so / libmsg_proto.so / libagw_ute_api_no_boost.so
   ```
2. 用 `-DNO_BOOST_CLIENT` 编译 `gw_api_boost/ute_mock_client/src/*.cpp`（10 个源文件），include 需补：
   - `ute_mock_client/include`、`src`、`ute_mock_client/` 本身（`api_net_time_common.h` 只在 `ute_mock_client/` 根下，最容易漏）
   - boost 1.62 头（`/home/lsz/work_repo/work_lib/3rd/boost_1_62_0`）——no_boost 变体仍用 `boost::bind`/`boost::format`，非"零 boost"
3. 链接需额外补 `-lboost_chrono -lboost_date_time`（`datautil.o` 用 `boost::chrono::system_clock::to_time_t`，缺失时报 `DSO missing from command line`）。
4. 产物：`mock_client` 385~409 KB + 4 个 `.so`，`ldd` 应指向 `./lib/libagw_ute_api_no_boost.so`。

## 5. 关键发现三：性能倒挂的根因是 Debug 构建

现成 `.so` 的 `CMakeCache.txt`：

```
CMAKE_BUILD_TYPE:STRING=Debug
CMAKE_CXX_FLAGS_DEBUG:STRING=-g
```

`objdump` 查 `ymm`/`vmovdqu` 向量化指令计数为 **0**（大量出现才说明 `-O3` 向量化）。142 时期用的是 Release。Debug 与 Release 在此相差约 40%，正好解释 4085 → 5680。

客户端侧 `-O2` / `-O3` 几乎无差别（5855 vs 5856），说明**瓶颈在库不在客户端**。

**教训：任何"现成产物"在当性能基线前，必须先验证 `CMAKE_BUILD_TYPE` / 优化级别，否则会得出"某变体更慢"的错误结论。**

## 6. 关键发现四：`gw_api_no_boost/api/src` 源码不完整，手工重建 Release 版失败

用 18 个 api 源 + `gw_external_message.cpp` 以 `-O3` 重编 `.so`，编译通过但链接失败：

```
对 'agw::AgwClient::SendMessage(unsigned int, std::shared_ptr<mp::RootPacket> const&)' 未定义的引用
（perf_runner.o / test_case_runner.o，多处）
```

核对源码：

- `agw_client.h:127` 声明了 `SendMessage(const ExternalMessageType, const ExternalMessagePtr&) ...`（RootPacket 版）；
- `agw_client.cpp` 只实现 4 个重载（`:20 :45 :50 :55`），**缺 RootPacket 版**。

原版 28 MB `libagw_ute_api_no_boost.so` 里含 `_ZN3agw13AgwClientImpl11SendMessageEjSt10shared_ptrIN2mp10RootPacketEE`，说明完整构建还通过 `add_subdirectory` 带入了其他子模块的自动生成实现。

**教训：头文件声明与 `.cpp` 实现不一致只在链接期暴露，单文件编译永远不报错；不要试图用「看起来是全部」的源文件列表重建大库。**

## 7. 下一步（未执行，待决策）

要复现 142 的 3613ns，唯一路径是在 49 的 `api/gw_api_no_boost/build/` 上：

```bash
cmake -DCMAKE_BUILD_TYPE=Release .. && make -j32
```

让 `add_subdirectory` 把全部子模块（含缺失的 RootPacket 重载）编进来，产物再拷到 42 重测。注意会覆盖现有 Debug 产物，先备份。

## 8. 通用清单（本次沉淀）

1. 双变体先 grep 变体宏（`NO_BOOST_CLIENT`），别硬拼 ABI。
2. 性能基线前先验 Release：`CMakeCache.txt` 的 `CMAKE_BUILD_TYPE` + `objdump` 看向量化。
3. 链接期"符号缺失"先看架构（`file`），架构错配会伪装成符号问题。
4. 声明/实现不匹配只在链接期暴露。
5. 生成的库/客户端不是全部源码可重建——先确认 `add_subdirectory` 的闭包。

## 相关文档

- `17da2e49-f417-4ac9-bd8f-c6c058eaf828`：gw_api_no_boost 三处 SVN 未提交改动的成因（boost→std 迁移、生成器不同步、`API_INNER_OUT` 探针），其中 `ute_client_handler_impl.cpp` 的三段打点正是定位 SendMessage 耗时（总 3.83µs，87% 在 `sendmsg`）的来源。
- `a4d51da0-5efc-41af-8a0f-2e44f521b13f`：容器内重建 mock_client / GLIBCXX 与 boost 抢占。
- `6cebe0bd-7ebc-44ee-8c94-55551983a76b`：mock_client 案例集与跑通口径。
