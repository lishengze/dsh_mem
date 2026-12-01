---
id: "ebf986e0-03f9-4760-894d-7663e8141612"
title: "FTE/UTE 直连登录打通与 mock_client 整套复测阻塞（2026-12-01）：api_fte 缺 TEST_UTE_API、sendlogin 注释态、ec=23 未闭环"
description: "可复用结论：mock_client 实际链接 api_fte 产物而该 CMakeLists 未定义 TEST_UTE_API 致直连块被编掉（判据 strings 计数）；直连登录必须由应用层发 800005 到 AGW 而非客户端自发；恢复宏内 sendlogin() 后登录与单用例通过，但整套仍 4/14 报 ec=23=kNoLoginNonrevert 未闭环；含 policy_id 覆盖口径与备份/回退状态。"
status: "active"
created_at: "2026-12-01T10:32:01.730Z"
updated_at: "2026-12-01T10:32:01.730Z"
content_hash: "5e704c4f5aa40c9909eb0681b0bcf40ebe4fc54593c7fe083e927c20191b3b08"
source_paths:
  - "DYS-FRAMEWORK/api/gw_api_boost/api_fte/CMakeLists.txt"
  - "DYS-FRAMEWORK/api/gw_api_boost/api/src/ute_client_handler_impl.cpp"
  - "DYS-FRAMEWORK/api/gw_api_boost/api/src/agw_client_impl.cpp"
  - "DYS-FRAMEWORK/api/gw_api_boost/ute_mock_client/src/mock_client.cpp"
  - "DYS-FRAMEWORK/api/gw_api_boost/ute_mock_client/include/callback_handler.h"
  - "svn_work/04-功能与业务缺陷/01-缺陷排查/264_UTE直连登录与功能复测阻塞_20261201.md"
  - "work_log/20261201.md"
session_ids:
  - "b2540e7e-e46e-4eb5-a611-f19592a97e8e"
memory_body_ids:
  []
---

# 背景与目标

容器 `otc` 内重建并部署 `ute / mock_client / shm_test_client / fte_perf_capture / api_net_time_capture`（`compile_fte_all.sh -r -trunk --local`，全 target 通过、0 error），目标是复测「共享内存 + 旧 API」两侧基线（深 8 / 沪 13）。自动降级 `NO_DSE`（容器无 `libabf_te.so`）不影响 SHM 策略通道：`main.cpp` 的 `is_shm_node_` 分支不在 `#ifndef NO_DSE` 内。

结论分三层：**SHM 侧通、API 登录与单用例通、API 整套未通**。

# 1. 根因一：mock_client 链接的是 `api_fte` 产物，而该 CMakeLists 没有直连宏

`-DTEST_UTE_API` 只在 `ute_api/CMakeLists.txt` 定义；mock_client 实际链接的却是 **`api_fte`** 的 `libagw_ute_api.so`，其 `CMakeLists.txt` 从未定义该宏 ⇒ 直连块被编掉，落回 AGW 路径（`locations=[]`）⇒ 无 `LogOnAns`、连接超时。

**判据（成本最低的现场校验）**：

```bash
strings libagw_ute_api.so | grep -c "API connect initializing"
# 旧版(缺宏) = 1 ；补宏复编后 = 0…以实际命中串为准，本次结论按「宏生效即命中数变化」比对
```

修复：在 `api_fte/CMakeLists.txt` 补 `add_definitions(-DTEST_UTE_API)`，复编后命中一致。

> 与该宏相关的既有审计见 `752247ff-59f6-4db8-8104-ca5f92d4c9db`（`agw_client_impl.cpp` 的 4 行 `#ifdef TEST_UTE_API` 守卫使 boost 树与线上 r88502 分叉；宏名被复用表达「是否支持直连」具误导性）。本篇补的是**下游事实**：真正被 mock_client 使用的产物来自 `api_fte`，因此「宏定义在哪棵树的哪个 CMakeLists」直接决定测试产物行为。

# 2. 根因二：`sendlogin()` 自 11-13（a2759950e）起被注释

原设计改由应用层发 800005，但**直连模式没有 AGW 的 800006 回执**，链路到此断开。现场判据：FTE 侧日志只有 `Accept a connection request`，关闭时才有 `no login for this endpoint`；客户端 15 s 超时。

修复（限定在测试宏内，不影响线上/AGW 路径）：在 `#ifdef TEST_UTE_API` 内恢复 `sendlogin()`。相关既有记录：`a4d51da0-5efc-41af-8a0f-2e44f521b13f`（sendlogin 注释态 P0 的来历与容器内重建路径）。

## 2.1 被否掉的正规路径（重要结论，避免再走一遍）

试过「客户端主动发 800005」：给 `CallbackHandler` 加 `ute_connected_`、TCP 建连后调用 `MockClient::send_ute_login()`（填 `fund_account_id/branch_id/account_id/cust_id/password/client_feature_code` + `GenerateClientSeqID`，`SendMessage(kAgwMsgCustLoginReq, …)`）。

实测日志：`UTE TCP 已建连，发送 800005 资金账号登录...` → 15 s 后 `等待连接/登录超时`，FTE 侧仍无登录记录。对照 `ute_client_handler_impl.cpp` 的相位分支可见：`Direct_Login_Phase::kMacIpCheckPassed` 只做 `set_cust_info`（缓存客户信息），`kLoginSucceeded` 分支才明确打印「Already logged in to UTE. Will not send login message 800005」。即 **800005 必须发往 AGW 并等 800006，客户端自发不能完成直连登录**。该两处客户端改动已全部回退。

# 3. 复测结果（同一构建：直连宏 + 登录报文都在）

| 侧 | 结果 |
|---|---|
| 共享内存（sz） | ✅ `===== SHM 测试成功 =====` |
| API 登录 | ✅ `UTE 客户登录成功`（此前恒超时），全流程只登录 1 次 |
| API 单用例（深圳委托买入） | ✅ `[PASS] 耗时 10ms` |
| API 整套（`config/test_cases/sz`，14 用例） | ❌ **4/14**；第 1 个用例后其余全部「发送请求失败 `ec=23`」 |

## 3.1 `ec=23` 的已知边界（未闭环）

`ec=23 = agw::kNoLoginNonrevert`，返回点 `agw_client_impl.cpp:1381`，判据是 `get_status() != uteapi::UTE_Status::kStatusLogOnSucc`（且 `!ngtp_revert`）。

已排除：**重连**（全程 `Close()` 只有 1 次且发生在最后）、**登录失败**（`UTE 客户登录成功` 全程 1 次、结果 1/1）。
待查方向：首个 ETF 用例（`ETF_申购_深圳_全持仓`）成功后，是否有分支把 direct-login 相位或 `gone_login_waiting_` 等待权推进到非预期状态。
下一步最小动作：在 `SendMessage` 返回 `kNoLoginNonrevert` 处临时打一行 `LOG_ERROR`，输出 `get_status()` / `get_direct_login_phase()` / `ngtp_revert`，跑整套定位是哪个用例改写了状态。

因此「沪深完整基线复测完成」这一结论**不成立**。

# 4. 用例数据：`policy_id` 覆盖口径

| 检查项 | 结果 |
|---|---|
| SHM 侧用例 + 客户端 | ✅ 已带 `policy_id`(4321)，与新布局一致（`ulStrategyKey` 前置、业务体偏移 106） |
| API 侧实际执行的 `config/test_cases/sz/cases/*.json`（15 个） | ⚠️ 仅 **2 个**带 `policy_id` |
| API 侧旧套件 `fte_combo.json` / `etf_combo.json` | ⚠️ 全部不含（本轮未被执行） |

判断：字段布局确实变了，但**缺 `policy_id` 不是本次失败主因**——缺字段只会发 0，不会产生 `ec=23`。建议主因闭环后再统一补齐，否则会掩盖真问题。

# 5. 仓库状态与备份

- **保留**：`api_fte/CMakeLists.txt`（+直连宏）、`ute_client_handler_impl.cpp`（宏内 `sendlogin()`）。
- **已还原**：`callback_handler.h/.cpp`、`mock_client.cpp`（`sendlogin()` 调用与 `ute_connected_` 等待逻辑全部撤销）。
- 备份目录：`/home/lsz/code/work/gt_test/backup_20261201/`（用例配置、CMakeLists、三个客户端源文件）。

# 6. 可复用教训

- **「宏定义了没有」要问「定义在哪个 CMakeLists、哪个产物被真正链接」**。同仓多套构建树（`ute_api` / `api_fte` / boost / no_boost）下，只看源码里的 `#ifdef` 会得出错误结论；用 `strings <实际 .so> | grep` 做产物级校验最快。
- **直连与网关登录的报文契约不同**：网关路径由 AGW 回 800006 驱动，直连路径没有该回执。任何「客户端自己发 800005」的绕行都要先对照 `Direct_Login_Phase` 分支语义，否则只是把超时从 connect 阶段挪到 login 阶段。
- **`ec` 码要立刻映射成枚举+返回行号**再排查（23→`kNoLoginNonrevert`→`agw_client_impl.cpp:1381`），比读日志猜状态快得多。
- **区分「数据不完整」与「主因」**：缺失字段（`policy_id` 发 0）不会产生状态类错误码，先闭环状态问题再补数据，避免用批量修补掩盖单点 bug。
- 整套回归的通过数要按「首个失败之后的连带失败」解释：4/14 中 10 个失败共享同一 `ec=23`，真实缺陷数远小于 10。

# 相关文档与路径

- 现场文档（落库 264 号，含 4 轮复查）：`svn_work/04-功能与业务缺陷/01-缺陷排查/264_UTE直连登录与功能复测阻塞_20261201.md`
- 过程记录：`work_log/20261201.md`
- 同主题 Managed Document：`752247ff-59f6-4db8-8104-ca5f92d4c9db`（`TEST_UTE_API` 守卫与产物分叉）、`a4d51da0-5efc-41af-8a0f-2e44f521b13f`（容器内重建 mock_client 与 sendlogin 注释态）、`7a2e993c-939c-4c17-b7b8-7aa6349d7866`（FTE 登录态残留类定因方法）
- `svn_work` 登记门禁：`task/review/check_doc_guide.sh`（导引数==实际文档数）、`check_doc_placement.sh`（必须归入 6 大类子目录）；本次新增 264 后导引 311/311 一致、合规。
