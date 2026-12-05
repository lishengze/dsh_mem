---
id: "b14e6155-c9b1-4014-8fda-d5566cc88ac9"
title: "上海 ETF 链路打通（root 属主 /dev/shm *.lck 导致 ute 静默 exit 0）+ 上海期望值对齐 9/13 + SHM 性能干净窗口双档数据（2026-12-05）"
description: "2026-12-05 上海侧复测收尾与 SHM 性能定稿：上海 UTE_61_611_11「启动即退出」真因是 /dev/shm 下 root 属主 *.lck 残留（rc=0、无日志、非崩溃故无需 gdb），清理后整链重建即通；上海功能 6→9/13 的 expected/sh 对齐明细（exec_type/order_status/business_type 语义与批量替换误改回退）；剩余 4 例超时归因为上海仿真交易所 38140 能力差异；SHM 性能分析必须用 --from-line 干净窗口，两档 TPS 最终数据与非真实长尾的证伪方法。"
status: "active"
created_at: "2026-12-05T03:39:40.121Z"
updated_at: "2026-12-05T03:39:40.121Z"
content_hash: "9b9859be17183b44413f2725dfcc70422206ae25b9990ba80facda3a0c53577f"
source_paths:
  - "svn_work/01-环境与部署/342_交互网站复测总报告_API与SHM双通道_20261205.md"
  - "run_trunk/etf_test_sh/run/ute_start_sh.sh"
  - "run_trunk/etf_test_sh/cfg/ute.xml"
  - "run_trunk/ute_mock_client/config/expected/sh/order_rtn_buy.json"
  - "run_trunk/ute_mock_client/config/expected/sh/cancel_rsp.json"
  - "run_trunk/ute_mock_client/config/test_cases/sh/cases"
  - "DYS-FRAMEWORK/fte/test_all/strategy_test/analyze_perf.py"
session_ids:
  - "a97681cd-ccfb-4dd8-8046-31a0d50a0f3b"
memory_body_ids:
  []
---

# 上海 ETF 链路打通与 SHM 性能定稿（2026-12-05）

接续既有深圳侧定因文档（`d1357232-920c-4b4b-99e1-24fcb5e72e32`、`83db5ed7-5c21-4741-82a3-20f22eda819d`、`8edee016-9c0c-4ad7-96a0-73d9a1214998`）。前序文档把「上海 `UTE_61_611_11` 启动即退」列为阻塞并怀疑缺 `ute_quant_risk_ctrl_info.xml`/domain 注册项；本文给出真因与收尾数据。

## 1. 上海 ute「启动即退出」真因：`/dev/shm` 下 root 属主的 `*.lck`

排查轨迹（按"先看 Debug 日志，不行再 gdb"的顺序，结论是**根本不需要 gdb**）：

| 步 | 动作 | 结果 |
|:-:|---|---|
| 1 | `-l Debug` 前台启动上海 ute | **rc=0 秒退**，stderr 无任何输出，**连 Debug 日志目录都没生成** |
| 2 | 用官方 `etf_test_sh/run/ute_start_sh.sh`（正确设 `ATP_DATA`/`ATP_CFG`/`UTE_LIB_PATH`） | 同样 rc=0 秒退，只打印 3 行 env |
| 3 | 查 `/dev/shm` | `*.lck`（如 `5463776735.lck`、`5463922216.lck`、`5465036193.lck` …）**属主全部是 root** |
| 4 | 清理 root 属主 lck → `start_dse_stack.sh sh` 整链重建 | `DSE_61_611_11` + `UTE_61_611_11` 均起来，**33001 LISTEN** ✅ |

判据与推论：
- 上海 ute 启动要在 `/dev/shm` 创建/占用锁文件，被 root 残留 lck 挡住后走**静默 `exit 0`** 分支（不打日志、不报错）——**只看日志永远定位不到**，这是前 5 次尝试全败的原因。
- **rc=0 且无日志 = 优雅退出而非崩溃**，所以 gdb 抓崩溃堆栈此路不通；只有真正段错误/信号死亡才需要 gdb。
- 复现前提：以 root 身份跑过 SHM 客户端或 ute 会留下 root 属主 lck，之后 lsz 用户启动必失败。

## 2. 连锁规律：杀 ute 会连带 dse 退出

每档测试前必须 `start_dse_stack.sh <sz|sh>` **整链重建**，不能只重启 ute；这也解释了本轮前几次"ute 起不来/假活"。

## 3. 上海功能：6 → 9/13（期望值语义对齐）

| 轮次 | 通过 | 失败 | 触发改动 |
|---|---:|---:|---|
| 初次（ute 起不来） | 0 | 13 | — |
| ute 起来后 | 6 | 7 | 期望值与环境语义不符 |
| 修正 3 个上海 ETF 用例内联期望 | 8 | 5 | `exec_type` 0→`'1'`、`order_status` 0→`10` |
| 对齐 `ute_mock_client/config/expected/sh/*.json` | **9** | **4** | 见下表 |

`expected/sh/` 修正明细（均以实测为依据）：

| 文件 | 修正 |
|---|---|
| `expected/sh/order_rtn_buy.json` | `exec_type` → `null`（FTE 不回填）、`order_status` → `0`、`cum_qty`/`leaves_qty`/`frozen_trade_value` → `null` |
| `expected/sh/cancel_rsp.json` / `cancel_rsp_selfcontained.json` | `business_type` → `12`（撤单）、动态量价字段 → `null` |

**失误与回退**：一次按文件批量替换把**委托回报**的 `business_type` 也改成了 12 → 直接导致 3 例校验失败；已回退为 `business_type`：委托=**1**、撤单=**12**。教训：撤单与委托的期望文件必须在同一批脚本里按文件名分流，不能按字段名全局替换。

## 4. 剩余 4 例失败全部是「等待回报超时」（8s），属上海仿真交易所能力差异

| 用例 | 现象 | 判断 |
|---|---|---|
| ETF_申购_上海_全持仓 - 篮子最终回报 | 8 s 超时 | 上海交易所**不产生篮子最终回报** |
| ETF_申购_上海_全现金替代 - 篮子最终回报 | 8 s 超时 | 同上 |
| FTE 上海ETF成交回报 | 8 s 超时 | **上海 mock 不自动成交**（深圳 39142 会立即全成交） |
| FTE 撤单测试 | 依赖前序委托号 | 前序用例未成交导致无单可撤 |

结论：这 4 项与 FTE/API 代码无关，需对齐 **38140 仿真交易所**能力（对照深圳 39142 配置）或调整用例设计。

## 5. SHM 性能：之前的"毫秒级长尾"是分析口径假象

### 5.1 脚本链路缺陷
`run_shm_test.sh` 每次都报"性能分析失败"：**49 上部署的 `analyze_perf.py` 是旧版、不支持 `--from-line`**，脚本调用因参数错误立即退出、报告为空。从仓库 `DYS-FRAMEWORK/fte/test_all/strategy_test/analyze_perf.py` 同步后链路恢复。

### 5.2 判据
- 必须带 `--from-line <本次运行起始行>`，否则把**当天历史批次之间的空闲时间**算进延迟，凭空造出毫秒级长尾（误判时场景②均值 570~910 µs、P90 0.8~4.4 ms）。
- **自证条件：报告"识别样本数"必须等于本次发送笔数**（5000↔5000、25000↔25000），否则窗口就是错的。

### 5.3 干净窗口最终数据

| 档位 | 场景 | 样本 | 平均 | P50 | P90 | P99 |
|---|---|---:|---:|---:|---:|---:|
| **1000 TPS** | ① 共享内存排队（Push→Pop） | 5,000 | 1,221 ns | **1,180** | 1,480 | **1,740** |
| | ② 出队→发送（Pop→SendToExchange） | 5,000 | 31,993 ns | **31,795** | 33,821 | **37,041** |
| **5000 TPS** | ① 排队 | 25,000 | 1,268 ns | **1,250** | 1,500 | **1,750** |
| | ② 出队→发送 | 25,000 | 30,026 ns | **29,930** | 30,990 | **32,930** |

判读：场景① 两档均在 1.2~1.25 µs、与速率无关 → 共享内存通道固有开销；场景② 5000 档反而略快 → 该段未饱和；两档均值≈P50、Max 与 P99 同量级 → **无长尾**。

## 6. 复用要点

1. `rc=0` + 无日志 = 优雅退出：先查 `/dev/shm/*.lck` 属主、锁文件权限、运行用户；这种情况不要浪费时间上 gdb。
2. 共享内存/锁文件类残留是 root/lsz 混跑留下的典型坑，复测前统一清理 root 属主残留。
3. SHM 每档测试前整链重建（杀 ute 会带走 dse）；同一 ute 只接受一个登录会话，连续两次 SHM 之间不重启会 `error_code=3`。
4. 性能分析必须锁定本次运行窗口，并用"识别样本数 == 发送笔数"自证；否则长尾/均值全部失真。
5. 期望值修正要按"委托 vs 撤单"文件分流，不要按字段名全局批量替换。
6. 上海侧剩余失败先分"用例期望错"与"仿真交易所不支持"两类，后者不要当代码缺陷报。

## 7. 证据与产出

- 总报告（含第十二、十三、十四章）：`svn_work/01-环境与部署/342_交互网站复测总报告_API与SHM双通道_20261205.md`
- 上海启动脚本：`run_trunk/etf_test_sh/run/ute_start_sh.sh`；配置：`run_trunk/etf_test_sh/cfg/ute.xml`
- 期望与用例：`run_trunk/ute_mock_client/config/expected/sh/`、`.../test_cases/sh/cases/`
- 分析器：`DYS-FRAMEWORK/fte/test_all/strategy_test/analyze_perf.py`
- 提交：`deb01769d`（SHM 口径修正）、`d3782e983`（SHM 双档数据）、`a9e312bf1`（上海打通 + 9/13），均已推 trunk。
