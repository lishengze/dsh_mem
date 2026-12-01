---
id: "e14790dc-92f6-48cc-8337-5b335d114e64"
title: "gt_svn 同步 r88703 与撤单用例改造（2026-12-01）：rsync --delete 误删恢复、wire ABI 106/108 卡点"
description: "2026-12-01 复测轮：mock_client 撤单用例用 setup 前置自包含改造后深 14/14、沪 13/13 通过；49 上 gt_svn 由 r87736 更新到 r88703 的纯净 export+rsync 路径与 --delete 误删 398 文件事故恢复法；编译被 check_wire_abi.sh 拦（TradeOrderReqLayout 106 vs 期望 108）的 A/B 岔口；gt_sit 仍无来源（无 .svn/.git，账号无 SIT_NGTP 权限）。"
status: "active"
created_at: "2026-12-01T14:31:42.382Z"
updated_at: "2026-12-01T14:31:42.382Z"
content_hash: "3a4e0ac1e90844dce736ba2b62df7fc15e5bbd08c8b79b97bbb66530c2169db3"
source_paths:
  - "DYS-FRAMEWORK/fte/test_all/check_wire_abi.sh"
session_ids:
  - "efb69a8d-c29d-4ab8-a2c1-94362c3502cb"
memory_body_ids:
  []
---

# gt_svn 同步 r88703 与撤单用例改造（2026-12-01）

> 来源：2026-12-01 复测轮的两项任务——① 完善 mock_client 撤单用例；② 更新 49 上的 gt_svn/gt_sit 代码。
> 关联文档：`d2d8435f-21da-4ebb-a207-25a1799cd569`（三仓编译与部署口径：`fte_all` 属本地自建、不在 SVN 基线）、`6eb8dfb8-9fb2-4eb2-84af-99641ec7da22`（三仓测试资产与数据管理方案）、`e29e0f3b-3ebd-4dc9-8332-23488b558f12`（gt_svn ETF 修复，沪市 buy_qty_unit 口径）。
> 凭据类信息不入库（本轮账号/密码为一次性 stdin 传入，不落盘、不写日志、不进仓库）。

## 1. 结论先行

- **撤单用例已改造完成**（只动测试客户端，不碰产品代码）：两份用例各自先下一笔委托拿到 `client_order_no` 再撤，配场景专用 expected。gt_trunk 上 API 功能深圳 **14/14**、上海 **13/13**，SHM 功能两侧各 **5/5**，0 失败 0 跳过。
- **49 上 gt_svn 已从 r87736 更新到 r88703**，但方式是「纯净 export + rsync 覆盖」，因为原工作副本有本地改动、`svn update` 后留下 2 个冲突文件，冲突态不能用来复测。
- **编译被本地契约自检拦下**：`TradeOrderReqLayout` 实测 106，脚本期望 108——即线上 02Trunk 的 `TradeOrderReq` 仍是**没有 `policy_id` 的 106 布局**，而 `check_wire_abi.sh` 是 trunk 侧为 `policy_id` 改造（108/124/116）加的守卫。走 A（纯线上代码，跳过自检）还是 B（打 policy_id 补丁）**待定**。
- **gt_sit 仍无法更新**：49 上该目录没有 `.svn`/`.git`（纯目录 + `patch/` 两个补丁），账号访问 `^/Src/SIT_NGTP/DYS-FRAMEWORK` 返回「禁止访问」，`/Src/` 也禁止列举。

## 2. 撤单用例改造（mock_client 侧）

原问题：撤单用例独立性差——直接撤一个不存在的委托，实测回报与用例 expected 全字段不符，首轮报 `字段校验失败`（`cum_qty`/`exec_type`/`frozen_trade_value`/`leaves_qty`/`ord_type`/`order_status`/`reject_reason_code`/`time_in_force` 8 个字段偏差；例如期望 `order_status=8`、`reject_reason_code=50046`，实际为 `0`）。

做法（用例自包含，避免用例间顺序依赖）：

1. `test_case_runner` 新增 `setup` 前置支持——用例内先下一笔委托、等回报拿到 `client_order_no`，再发主请求（撤单），随后清回报避免污染后续校验。
2. 两份撤单用例补 `setup`，并各配**场景专用 expected**（原 `cancel_rsp.json` 保留给「跟在卖出后面」的旧场景）：
   - 深圳 `expected/sz/cancel_rsp_buy_setup.json`——撤的是已成交买单 → `order_status=8` / `reject_reason_code=50046`；
   - 上海 `expected/sh/cancel_rsp_selfcontained.json`——该单未成交即撤 → `order_status=0`，正常受理。
3. 验证口径：逐用例隔离执行（前置条件缺失时尽力组合同进程重跑），报告区分 通过/失败/跳过。

测试根：`/mnt/work/gt_test/run_trunk/ute_mock_client/config/test_cases/{sz,sh}`（sz 14 例、sh 13 例）。

## 3. 49 上 gt_svn 的更新路径（可复用）

| 步骤 | 命令要点 | 结果 |
|---|---|---|
| 查远端最新 | `svn info -r HEAD`（需先解决 SSL 主机名不匹配/凭据） | 远端 **r88703**，本地 WC 在 r87736 |
| 直接 update | `svn update` | 到位，但 WC 有本地改动 → **2 个文件冲突**（`api/gw_api_boost/api/src/agw_client_impl.cpp`、`fte/src/business/uplink_biz_processor.cpp`），不可用于复测 |
| 改走纯净导出 | `svn export ...@88703` → `/home/lsz/code/gt_svn_clean_88703`（约 2.3G） | 无冲突、无 `.svn` |
| 落到运行仓 | `rsync`（**不要 `--delete`**）覆盖到 `/home/lsz/code/work/gt_svn/DYS-FRAMEWORK` | 148 处改动、0 删除 |

排障线索：SVN 服务器曾报 `E230001 certificate issued for a different hostname`（证书与 `10.181.100.115` 名不符）、`E215004 No more credentials`；`jyjs2.svn.gtja.net` 域名不可解析；本机原本无 svn 客户端。

## 4. 坑一：`rsync --delete` 会删掉不在 SVN 基线里的本地脚手架

首次覆盖时带了 `--delete`，把 gt_svn 里**未纳入 SVN 导出范围**的本地资产清掉：git 视角「改动/删除 547 处，其中被删的已跟踪文件 398 个」（`fte_all`、`svn_work`、`deploy` 等本地自建目录正是这类，参见 `d2d8435f` 的归属判定）。

恢复：在该 git 仓 `git checkout -- .` 一次性复原（恢复后剩 4 处本地改动），再**不带 `--delete`** 重放纯净树。另注意 rsync `chgrp ... Operation not permitted` 与 `cannot delete non-empty directory: fte_all` 属非致命告警，但会以 exit 23 结束，别当成成功。

## 5. 坑二：编译被 `check_wire_abi.sh` 拦下（106 vs 108）

`compile_fte_all.sh` 会调用 `<repo>/DYS-FRAMEWORK/fte/test_all/check_wire_abi.sh` 做跨通道字节契约自检，未通过即终止编译：

```
ERROR: 跨通道字节契约自检未通过，已终止编译。
  [FAIL] sizeof(TradeOrderReqLayout) = 106 (期望 108)
```

脚本期望值（与 `svn_work/108` 方案文档一致）：`EXP_INFO_POLICY=36`（绝对偏移 70+36=106）、`EXP_REQ_LAYOUT=108`（message:: 有效字段长度）、`EXP_REQ_SHM=124`（8 key + 108 body + 8 pad）、`EXP_REQ_GW=116`（108 有效 + 8 reserved）；并校验 `policy_id` 绝对偏移在三个通道完全一致。

含义：**policy_id 改造仍在本地/trunk 侧，尚未进线上 02Trunk**。因此复测线上代码时两条路：

| 方案 | 做法 | 代价 |
|---|---|---|
| A（推荐，贴合「测纯线上代码」原意） | 编译时跳过该自检，FTE 与 API 客户端都用 gt_svn 自己的 106 布局 | 按 108 写的本地用例（如 `policy_id` 透传）不适用，需相应调整 |
| B | 把 trunk 的 policy_id 改造打到 gt_svn 再编 | 测的就不是纯线上代码 |

`uplink_biz_processor.cpp` 的 md5 可作版本身份判定：gt_svn 线上/纯净树 `df480a86eef79823006a9b215b8c32a1`（11-13 18:24），gt_trunk 侧为 `39204394ee0b2e783f97dd08aafb3aca`。

## 6. 待办（本轮未完成）

1. 用户拍板 A/B 后，编译 + 沪深两市场完整功能复测（含 SHM）。
2. gt_sit 更新来源待确认：需给 SIT 分支完整 URL，或确认「按 gt_svn 同步后打 `patch/` 两个补丁」（`patch_01_branchid_normalize.patch`、`patch_02_no_dse_drop_thread.patch`）。
