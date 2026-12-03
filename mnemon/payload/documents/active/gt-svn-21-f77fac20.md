---
id: "f77fac20-03e4-4732-b6cf-fb91f7744cc3"
title: "gt_svn 复测收口：沪市用例断言修复、控制台先停再起、21 个问题总账"
description: "沪市买入/撤单两条用例的真实失败机理（期望口径 + 跨用例尾随回报污染）与 JSON 层解法；控制台 func/capture 补「停止链路（重置会话）」；从本机 docker 首测到远程收口的 21 个问题总账与换机复测检查清单（svn_work/44）。"
status: "active"
created_at: "2026-11-04T08:06:11.299Z"
updated_at: "2026-11-04T08:06:11.299Z"
content_hash: "a1d85e1afba0c7fb13b72e1fd4a0b1b36b84f692ba1b9de80827cd8321e47f4b"
source_paths:
  - "svn_work/44_gt_svn复测问题总账_20261104.md"
  - "svn_work/42_gt_svn远程复测报告_20261104.md"
  - "DYS-FRAMEWORK/fte/test_all/webui/actions.py"
  - "DYS-FRAMEWORK/api/gw_api_boost/ute_mock_client/config/test_cases/sh/fte_combo.json"
  - "DYS-FRAMEWORK/api/gw_api_boost/ute_mock_client/config/expected/sh/order_rtn_buy.json"
session_ids:
  - "session-247cfb95-61bf-4361-b066-84120e55ea5a"
memory_body_ids:
  []
---

# gt_svn 复测收口（2026-11-04 夜）

## 一、沪市两条用例：真实机理都是「用例问题」，不是产品回归

### 1. FTE 委托买入测试
- 现象：仅 `exec_type` 不符（期望空、实际 1）。
- 实测序列：上海一笔现货委托连发 **3 条 order_rtn** —— `exec_type=1/st=10` → `exec_type=''/st=10` → `exec_type=''/st=0`。
- 用例等待逻辑（`wait_for_order`）在「exec_type != '0'」时即返回，取到的是首条即报单确认，故期望文件应按首条写 `exec_type='1'`（原文件写成空，是旧口径）。

### 2. FTE 撤单测试
- 现象：一片字段不符（`cum_qty 期望100 实际0`、`order_status 期望8 实际0`…）。
- 真相：抓 debug 日志后确认**撤单真实应答完全正确**（`exec_type=1, order_status=8, cum_qty=100, leaves_qty=0, reject_reason_code=50046`）。
- 机理：上一用例的**尾条回报在下一用例 reset() 之后**才到达，覆盖 `last_order_fields_`，撤单断言读到的是上一条委托的数据。
- 解法（不改客户端代码）：在撤单前插一个 `wait_heartbeat` 用例静默 1.5 s，让尾条先落完，再进入撤单用例让 reset() 清空。

### 3. 结果
沪市 **14/14 连跑两次全通过**（原 13 例 + 1 条静默用例），深市 **8/8** 不受影响。

## 二、控制台：func/capture 必须先停再起

`actions.py` 的 capture 原本只有「启动链路 → 预热 30s → 性能测试」。压测会在 FTE 侧留下 CLOSE-WAIT 会话与 Recv-Q 积压，不重启则后续档位一律「等待连接/登录超时」。

现在 capture = **停止链路（重置会话）→ 启动链路 → 预热 30s → 性能测试**；func 同样先停再起。步骤与手工口径一致。

## 三、问题总账（21 条）

完整清单见仓库 `svn_work/44_gt_svn复测问题总账_20261104.md`，按四类：环境/部署 7、测试口径/数据 8、工具链/用例 4、工程流程 2。

最值钱的六条：
1. **5461 = 队列容量**（16384 ÷ 3），不是吞吐上限；靠 gdb 抓栈一次定位，不是再跑一轮。
2. **跨用例尾随回报会污染下一条用例**：异步回报 + reset 时序是根因，靠「静默等待」而非改断言值。
3. **退出码不等于结论**：mock_client 退出 SIGBUS(135)，需按本次报告归一。
4. **源码 mtime 晚于产物 = 整轮无效**：复测第一步先比对 mtime/md5。
5. **工具链必须同源**：部署的 ute_mock_client 由新一代 API 编译，两棵树都编不过；ETF 1010 vs 1007 也是同源差异。
6. **跨环境比时延先对齐条件**（绑核/隔离核/日志级别/mock 行为）。

## 四、可复用检查清单

1. 比对源码与产物 mtime/md5；不一致先重编重部。
2. 构建目录属主必须是当前用户。
3. Windows 传来的脚本先 `sed -i 's/\r$//'` + `bash -n`。
4. 确认 ute_mock_client 与 libagw_ute_api 同批。
5. 构建带 `-DFTE_NETCARD_TEST`。
6. 每档性能：stop → clear → start → 预热 30s → 单档单跑；`--config` 只给相对文件名。
7. 看报告：发送失败=0、套接字丢包=0、样本数≈发送数；样本数出现固定值先怀疑机制上限。
8. 用例失败先抓 debug 日志看真实回报序列，别急着怀疑产品。
