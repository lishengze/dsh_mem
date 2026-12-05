---
id: "8edee016-9c0c-4ad7-96a0-73d9a1214998"
title: "深圳 UTE/FTE 复测续：登录打通后 SIGBUS 定为退出期、expected_response 误加 policy_id 修正、通过率 5→9→10/13 与本地↔服务器内容一致性（2026-12-05）"
description: "接续既有「121 指向/旧二进制/lsz」定因篇：记录登录打通后的卡点演变与 SIGBUS 定性（仅退出阶段、不阻塞用例）、批量补 policy_id 误改 expected_response 的失误与修正、13 用例通过率 5→9→10 的三轮演进、剩余 3 例的性质区分（2 例期望语义待对齐 + 撤单 order_qty=200000000 疑似未填充）、以及 rsync 全量比对证明本地与 49 服务器代码内容零差异、案例以本地为源升级并双端同步的方法与判据。"
status: "active"
created_at: "2026-12-05T00:50:32.304Z"
updated_at: "2026-12-05T00:50:32.304Z"
content_hash: "8e5ec0ef324716ffc0db6f6937b59c326f1d5a369bdfc7b220132b7c3d50278c"
source_paths:
  - "run_trunk/etf_test_sz/cfg/ute.xml"
  - "run_trunk/recover_sz.sh"
  - "run_trunk/start_dse_stack.sh"
  - "run_trunk/run_test.sh"
  - "DYS-FRAMEWORK/api/gw_api_boost/ute_mock_client/config/test_cases"
  - "DYS-FRAMEWORK/api/gw_api_boost/ute_mock_client/config/expected/sz"
  - "svn_work/01-环境与部署/340_交互网站复测_51链路打通与SIGBUS定位_20261205.md"
  - "work_log/20261205.md"
session_ids:
  - "40b3ad0a-ecc8-4af7-9845-ec183dce0348"
memory_body_ids:
  []
---

# 定位与前置

本篇是 2026-12-05 深圳交互网站复测的**后半程**记录，接续 `d1357232-920c-4b4b-99e1-24fcb5e72e32`（定因篇：`ute.xml` 指向已重装 121、`run_trunk/ute` 为旧二进制、ute 必须以 `lsz` 运行、`run_test.sh` 不清理旧报告）。定因篇结尾的遗留阻塞是「`mock_client` 登录超时 + ute 假活」，本篇的起点是该阻塞被清 shm + 按序重启后消失、**`UTE 客户登录成功` 首次出现**。

相关既有文档：`ebf986e0-03f9-4760-894d-7663e8141612`（直连登录宏 `TEST_UTE_API` / `sendlogin()` 的来历）、`51efb827-9f8b-46f2-a622-052e13c4e3a8`（SIGBUS 退出期全局析构、栈被 `"Success"` 覆盖的源码级根因）、`008c711d-2f32-4853-ad4d-729bf5339feb`（端口全链路对照）。

# 1. 卡点演变 A→E（一条链上逐段排除）

| 阶段 | 现象 | 判定 |
|---|---|---|
| A | 委托全被拒（50042 / 28）、抓包 0 样本 | 网关指向 121 |
| B | ute 日志停在 `IO service thread has been stoped` | 清 `/dev/shm` + 重启 dse 后消失（假活） |
| C | 登录超时 | 客户端二进制 / `libagw_ute_api.so` 落后 |
| D | **`UTE 客户登录成功`** | **链路已通** |
| E | 登录后立即 SIGBUS(135) | 见第 2 节 |

清 shm 时注意残留是**目录**而非文件：`rm: cannot remove '/dev/shm/ami_ds_sz': Is a directory`，需 `rm -rf`。

# 2. SIGBUS 定性：只在退出阶段，不阻塞用例（A/B 对照）

崩溃点：

```text
Program terminated with signal SIGBUS, Bus error.
#0  0x0073736563637553 in ?? ()
```

`0x0073736563637553` 按字节是 `53 75 63 63 65 73 73` = ASCII **"Success"** —— 返回地址被相邻字符串常量覆盖，属内存/结构体布局被破坏（源码级根因见 `51efb827-…`：退出阶段全局析构、后台线程访问已销毁对象）。

**A/B 对照才是本轮关键判据**：

| 组合 | 结果 |
|---|---|
| 新构建 ute + 新 client + 新 lib | 登录成功 → SIGBUS → **无报告** |
| 12-01 三件套 + 121→42 配置修复 | 登录成功 → **报告正常产出**，SIGBUS 仅出现在退出阶段 |

⇒ SIGBUS 是**独立缺陷**，不阻塞用例结论；但「退出码 135 且无新报告」仍不得当作有效结果（与定因篇的报告 mtime 纪律合用）。

# 3. 批量补字段的失误与修正：`policy_id` 只能进 `request`

「委托字段增加」要求用例补 `policy_id`。首轮批量脚本以「含 `market_id` 且含 `order_qty`」识别字段块，**把 `expected_response` 子树也一起改了**。42 交易所回报中并没有该字段，于是 5 个用例报：

```text
字段[policy_id]未在回报中找到
```

修正口径：**`request.fields` 保留 `policy_id`；`expected_response` 子树清除该字段**（14 个文件修正）。校验方式：`policy_id` 在每个用例文件中出现次数应恰为 1（仅在 request）。

> 结论：`expected/` 下的期望文件无需随字段增加而升级；把新增字段写进期望值 = 自己造一条对方永远不会发的断言。

# 4. 通过率演进（深圳 13 用例）

| 轮次 | 通过 | 失败 | 触发改动 |
|---|---:|---:|---|
| 初始（121 指向 + 旧数据） | 4 | 9（且报告过期） | — |
| 清 `expected_response` 里的 `policy_id` | 9 | 4 | 失误修正 |
| 案例以本地为源升级并双端同步 | **10** | 3 | 同步 + `exec_type` 一例对齐 |

50042 / 28 拒单在此过程中彻底消失（网关指向修复生效），登录、心跳、静默、ETF 申购类全部通过。

# 5. 剩余 3 例：性质必须区分，不能一律改成实际值

| 用例 | 期望 vs 实际 | 性质 |
|---|---|---|
| 深圳委托买入 | `exec_type` 1→**0**；`order_status` 10→**0** | 期望语义待对齐（FTE 返回「新订单/未成交」） |
| 深圳委托卖出 | 同上（另有 `frozen_trade_value` 10000→0） | 同上 |
| 深圳撤单 | `business_type` 1→**12**；`order_qty`/`cum_qty` 100→**200000000** | ⚠️ **疑似字段未填充** |

`order_qty = 200000000`（2e8）不像正常委托量，更像未初始化内存 —— 这是**真实缺陷线索**，不能用「改期望值」掩盖。判读顺序：先抓该回报原始报文，判定「未填充（缺陷）」还是「语义不同（如剩余量）」；再对前两例按 FTE 实际语义修正期望，并把「成交后」另立为独立用例（避免一个用例同时断言未成交与已成交）。

# 6. 本地 ↔ 服务器代码一致性（可复用判据）

```bash
rsync -azn --itemize-changes <local>/ <remote>:<path>/   # 全量比对，仅 dry-run
```

判据：看 itemize 输出的**第 3 位**（内容差异标记 `c`/`s`）。

| 分类 | 数量 |
|---|---:|
| 差异条目总数 | 10,873 |
| **内容差异（第 3 位 = c/s）** | **0** |
| 仅元数据差异（mtime / 属主 / 属组） | 10,873 |

⇒ 服务器与本地代码**内容完全一致**，差异只是此前用 root 同步留下的属主与时间戳；若要在 49 上构建，需先 `chown -R lsz:lsz`。

**案例同步口径**：以**本地为源**升级（扫描 34 个本地用例 → 升级 19 个补 `policy_id`），再 `rsync --delete`（先备份）同步到 49；同步后 sz 用例数 14 → 15，与本地一致。备份包内容可用于回滚与「同步前后 diff」举证。

# 7. 入口与运维脚本（本轮新增）

- 一键恢复：`run_trunk/recover_sz.sh`（清 shm → 起 ds / dse / mock_exch → 起 fte）。
- 栈启动：`start_dse_stack.sh` / README 同目录；日志显示分 4 段「[1/4] ds → [2/4] dse → [3/4] mock交易所 → [4/4] fte」。
- 端口：dse `5221/5222`，ute `33002/35001`，mock_exch `39142`（ETF）/`39143`（现货）。
- 平台信息正常态判据：ute 日志出现 `sz_binary.cpp DealPlatformInfo … Partition_no 1`。

# 8. 复用要点

1. **`pkill` 报 `Operation not permitted`** 时进程仍在，须换身份/确认属主，不能当作已清理 —— 否则下一轮 ute 因 `Listen failed: bind: Address already in use` 启动即失败（`local_port: 33002`）。
2. 批量脚本改测试数据时，**先划分「请求域 / 期望域」两个子树**；用「同一字段每文件只应出现 N 次」做机械校验，比人工 review 更早发现越界改动。
3. 「进程退出码非 0」与「用例结果无效」是两件事：SIGBUS 在退出期时报告可完整落盘；但「无新报告」必须判无效（配合 `rm -f` 旧报告 + 核 mtime）。
4. 期望值不等于实际值是**数据治理**，期望值出现 2e8 这类量级异常是**缺陷线索**；两者处置方式相反，先定性再改。
5. 跨机一致性用 `rsync --itemize-changes` 的第 3 位做判据，可一次性把「元数据差异」从「代码差异」里摘出来，避免 1 万条 diff 淹没结论。

# 9. 产出

- 工作日志：`work_log/20261205.md`（含失误、修正、A/B 与 9/13、10/13 数据）
- 复测文档：`svn_work/01-环境与部署/340_交互网站复测_51链路打通与SIGBUS定位_20261205.md`
- 提交（trunk，已推送）：`679512f42`、`0ebc73b8a`、`23454ceb0`
