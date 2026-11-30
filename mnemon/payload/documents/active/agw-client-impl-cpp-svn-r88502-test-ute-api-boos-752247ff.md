---
id: "752247ff-59f6-4db8-8104-ca5f92d4c9db"
title: "agw_client_impl.cpp 相对线上 SVN r88502 的差异审计：TEST_UTE_API 守卫使 boost 树丢失 UTE 直连（2026-11-30）"
description: "gt_trunk 中 gw_api_boost/api/src/agw_client_impl.cpp 工作副本与线上 SVN HEAD 的差异（仅 4 行 / 2 处，全是 #ifdef TEST_UTE_API 守卫）审计：宏只由 no_boost 的 ute_api/CMakeLists.txt 无条件定义，故对 no_boost 冗余、对 boost 树会编掉 UTE 直连块造成与上游行为分叉；含比对命令口径、证据链、修改建议与验证清单。"
status: "active"
created_at: "2026-11-30T06:01:35.058Z"
updated_at: "2026-11-30T06:01:35.058Z"
content_hash: "9f6554b2e3da38b4cbf90148a57d786ab5bd6075c3423c02dcb8047051fadb45"
source_paths:
  - "DYS-FRAMEWORK/api/gw_api_boost/api/src/agw_client_impl.cpp"
  - "DYS-FRAMEWORK/api/gw_api_no_boost/api/src/agw_client_impl.cpp"
  - "DYS-FRAMEWORK/api/gw_api_no_boost/ute_api/CMakeLists.txt"
  - "DYS-FRAMEWORK/api/gw_api_boost/ute_api/CMakeLists.txt"
  - "DYS-FRAMEWORK/api/gw_api_boost/CMakeLists.txt"
  - "work_log/20261130.md"
session_ids:
  - "7428f50d-0c4b-485f-98ae-9108c8f99514"
memory_body_ids:
  []
---

# agw_client_impl.cpp 相对线上 r88502：差异只有 4 行，且是不必要的编译守卫

核查日期 2026-11-30。工作副本 `/mnt/work/gt_trunk/DYS-FRAMEWORK`（WC 根 r87082 混合版本），
目标文件 `api/gw_api_boost/api/src/agw_client_impl.cpp`。
`svn` 命令必须在 **`docker exec otc`** 容器内执行才有效（宿主直接跑无效）。

相关既有口径（不重复其内容）：P0-1 补丁化与「UTE 直连段去 `/* */`」的提交前剥离/提交后恢复流程见
`807216fd-8810-4b4e-8201-06318e73736a`；no_boost 树三处 `M` 改动与「git 侧 `M` 是 TEST_UTE_API 相关 ifdef」的提示见
`17da2e49-f417-4ac9-bd8f-c6c058eaf828`。

## 1. 比对口径与版本

| 项 | 值 |
|---|---|
| 该文件 BASE | **r88499** |
| 线上 HEAD | **r88502**；该文件最后线上变更 **r88496**（2026-11-30 03:00，作者 113939）|
| 命令 | `svn diff <file>`（BASE→WC）、`svn diff -r HEAD <file>`（WC→线上）、`svn cat -r HEAD <file>` |

结论：相对线上 **只有 2 处 hunk、共 4 行新增**（`svn diff -r HEAD` 差异行数 2 块 / 4 行），
没有夹带其它改动，无冲突标记。

## 2. 差异内容

```diff
@@ -1989,6 +1989,7 @@
 	ute_client_handler_.set_properties(properties);
 
+#ifdef TEST_UTE_API
 	// =====【重要】以下为 UTE 直连模式的连接建立逻辑，不可注释掉 …
@@ -2066,8 +2067,13 @@
         return kSuccess;
     }
+
+// FOR TEST_UTE_API
+#endif
+
+// FOR AGW_UTE_API
 #endif
 
 	user_ = properties.GetValue(config_key::kUser, "");
```

即把「`ute_switch` 判断 → `ute_client_.Connect()` → 补齐 `user_/guomi_password_/user_type_/password_`
→ `return kSuccess`」这一整块 **UTE 直连恢复块** 包进 `#ifdef TEST_UTE_API`。
`svn cat -r HEAD` 证实：线上 r88496 已把该块**无条件**放在 `#ifdef AGW_UTE_API` 内（含 P0 早返回修复与注释）。

## 3. 宏定义事实（全仓 grep 仅一处）

| 构建树 | `TEST_UTE_API` | 效果 |
|---|---|---|
| `api/gw_api_no_boost/ute_api/CMakeLists.txt:122` | ✅ 无条件定义 | 直连块保留，行为不变（守卫恒真、**冗余**）|
| `api/gw_api_boost/ute_api` | ❌ 未定义（`CMakeLists.txt` 只定义 `AGW_UTE_API` 等）| 直连块被编掉 → boost 版 `libagw_ute_api.so` 退回纯 AGW 行为 |

## 4. 判定（审计结论，非已执行变更）

**不必要。** 该守卫不是「与线上一致」，而是**制造 boost 树与线上的分叉**：若用 boost 版
`libagw_ute_api.so` 跑 `ute_switch=1` 的 UTE 直连用例，`ute_client_.Connect()` 不再被调用 →
落回 AGW 路径（`connection/*.json` 里 `locations=[]`）→ 登录无 `LogOnAns`、连接超时，
且 UTE 侧日志无连接记录（该现象在历史记录中被描述为「整块被 `/* */` 包住」的 P0 故障）。
宏名也具误导性：`TEST_UTE_API` 本应是测试/性能探针开关，被复用来表达「是否支持直连」。

### 修改建议（按优先级）

1. **推荐**：删掉这 4 行守卫，恢复与线上 r88502 一致（两树都支持 UTE 直连）。
2. 若确实只要 no_boost 支持直连：改用语义明确的宏（如 `UTE_DIRECT_CONNECT`），在两树 CMake 显式定义/不定义并注明原因，不要依赖「no_boost 恰好定义了 `TEST_UTE_API`」。
3. 任何改动后都在容器内分别重编 boost / no_boost 的 `ute_api`，并跑 GW 用例（历史基线 5/5）。

## 5. 状态与旁证

- 该 4 行改动 **既未提交 git 也未提交 SVN**（`git status` 中该文件为 `M`，是本次核查时工作区唯一内容修改）；文件 mtime 2026-11-30 05:49，早于核查会话操作时间，疑似更早会话/脚本写入。
- 两树编译产物存在且时间不同：`gw_api_boost/ute_api/build/libagw_ute_api.so`（2026-11-26 12:10）、
  `gw_api_no_boost/build/ute_api/libagw_ute_api_no_boost.so`（2026-11-27 05:55）；产物里已含相关符号串。
- 同目录残留备份文件（未纳管 `?`）：`agw_client_impl.cpp.bak_20261112`、`ute_client_handler_impl.cpp.bak_20261113`、
  `.bak_premutex_20261113`、`.bak_presendlogin_20261113`。
- 审计过程已追加到 `work_log/20261130.md`（未提交）。**结论尚未落地，等用户选择方案 1 或 2。**
