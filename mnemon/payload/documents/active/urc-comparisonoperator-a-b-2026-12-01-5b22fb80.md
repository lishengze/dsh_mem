---
id: "5b22fb80-fd52-4622-b01e-3be13e51acc9"
title: "URC 风控规则根因定位与成本度量：ComparisonOperator 语义、阈值真源、A/B 基线漂移（2026-12-01）"
description: "URC RiskEngine「配了规则却不拒单」的最终根因（ComparisonOperator=4 是等于不是大于、阈值真源在 indicator_parameter 而非 factor_parameter）、双向验证闭环、22 条规则压测与 T4→T6 纯计算成本 155 ns/条，以及「加规则反而更快」实为跨会话基线漂移的 A/B 方法论。承接文档 82ac9c80 的未定结论。"
status: "active"
created_at: "2026-12-01T10:06:13.133Z"
updated_at: "2026-12-01T10:06:13.133Z"
content_hash: "fcaf6129b2e68b6188267f0933adfff77687cf1e2107e6d2d17e7be3ad8b8d8d"
source_paths:
  - "DYS-FRAMEWORK/urc/urc/src/node/normal_indicator_node.cpp"
  - "DYS-FRAMEWORK/urc/urc/src/var/indicator_parameter_mgr.cpp"
  - "DYS-FRAMEWORK/urc/urc/src/risk_engine.cpp"
  - "svn_work/07-URC组件专题/263_风控规则体系与20条规则设计_20261201.md"
  - "svn_work/07-URC组件专题/264_风控规则压测结果_22条规则_耗时分析_20261201.md"
  - "svn_work/07-URC组件专题/265_风控规则A-B对照与纯计算成本分析_20261201.md"
session_ids:
  - "b8bd65db-b2fc-4d90-94d1-972eaa63dc91"
memory_body_ids:
  []
---

# URC 风控规则：根因、验证闭环与成本度量

> 承接文档 `82ac9c80-1793-47e1-9bb4-8bf9132ee64b`（六轮定位，末段留下三个未定口径：(a) `ComparisonOperator` 语义、(b) 因子累计口径、(c) `LimitTimes` 是否需命中 N 次）。本文给出 (a)(b) 的结论并完成双向验证；项目内正式记录见 `svn_work/07-URC组件专题/` 的 263（389 行，七次尝试全过程）、264（22 条规则压测与耗时）、265（A/B 对照与纯计算成本）。

## 1. 决定性根因：`ComparisonOperator` 的 4 是「等于」，不是「大于」

`normal_indicator_node.cpp` 的 `CompareBigResult()` 用 `idc_value - idc_threshold` 后按枚举分支判定，真实语义表：

```text
0 = "<"    1 = "<="    2 = ">"    3 = ">="    4 = "="    5 = "!="
```

参考配置集一律写 `4`，一直被当作「大于」使用。实际是**等于**：累计金额 399,970,000 与阈值 1 永远 `==` 不成立，所以规则**永不触发**——这一条解释了此前所有调整（账户号 / 市场号 / `RuleLevel` / 阈值大小 / 账户绑定 / `factor_parameter`）为何全部无效。改为 `2`（大于）后立即生效。

## 2. 第二处关键修正：阈值的真源在 `indicator_parameter.xml`

| 文件 | 实际作用 |
|---|---|
| `factor_parameter.xml` 的 `ParamValue` | 因子参数，**不参与最终阈值比较** |
| `indicator_parameter.xml` 的 `WarnValue` / `AlarmValue` | **真正参与比较的阈值** |

`indicator_parameter_mgr.cpp` 直接把这些字段读进 `IndicatorParameter::warn_value / alarm_value`，`NormalIndicatorNode::ProcessResultAlarm/ProcessResultWarn` 再用它们做 `CompareBigResult`。此前只改 `factor_parameter` 等于改错了地方。

语义细节：`ProcessResultWarn` 先看 `alarm_result`，为真则直接返回（报警级优先），否则才比 `warn_value`。

## 3. 双向验证闭环（防「假通过」）

| 配置 | 段3 指标值日志 | 结果 |
|---|---|---|
| 阈值 1 + 算子 4 | `cur=399,970,000 warn_value=1 alarm=0` | 0 拒单（等于判据不成立） |
| 阈值 1 + 算子 2 | `cur=10000 warn_value=1 alarm=1 warning=1` | **20,000 笔全拒** |
| 阈值 1e15 + 算子 2 | `cur=399,990,000 warn_value=1e15 alarm=0` | 0 拒单、匹配 199.99% |

收紧必拦、放宽必放行，链路（账户绑定 → RuleInfo 加载 → 段1 预过滤 → 段2 计算 → 段3 阈值比较 → 拒单/放行）双向闭环，才可判为真通过。仅看「0 拒单」不能区分「规则放行」与「规则未触发」。

## 4. 22 条规则配置与压测（1000 TPS × 20 s = 20,000 笔/轮）

最终为**纯配置、零代码改动**：`rule.xml` 22 条（原 2 + 新增 20，`RuleLevel=1`、`MarketID=0`、`LimitTimes=1`）、`rule_indicator.xml` 16 个指标（去重后）、`indicator_parameter.xml` 23 条阈值（算子 2、`Warn/Alarm=1e15`）、`account_rule.xml` 20 条绑定。「单位时间委托笔数」类规则消费 CLOCK 时间片推进的 `CurrentTime`，是时间片第一次真正参与风控判断。

启动校验（必须看，防假通过）：`rule loaded=22`、`account_rule loaded=20`、`indicator_parameter loaded=23`、到交易所连接 2 条 ESTAB、启动失败关键字 0。

| 轮 | 匹配 | 拒单 | SendMessage | T4→T6 风控 | T8→T9 write | 端到端 P50 |
|---|---|---:|---:|---:|---:|---:|
| R2 | 199.99% | 0 | 3,809 ns | — | 3,510 ns | 20,070 ns |
| R3 | 199.99% | 0 | 3,748 ns | 3,900 ns | 3,600 ns | 18,640 ns |

R3 P90 端到端 22,030 ns、P99 26,470 ns。

## 5. 成本度量的正确做法：A/B 同会话交替

「加了 22 条规则反而更快」的初判是**测量假象**。264 号用的是**上午不同会话**的基线（端到端 21,130~22,250），而本次空对照实测只有 18,020~18,040——基线本身漂移约 3,000 ns，比要测的效应（约 2,100 ns）还大。

同会话、交替、同负载、同绑核的 A/B（各两轮）：

| 指标 | 空风控 | 22 条规则 | 差 |
|---|---:|---:|---:|
| T4→T6 风控段 | **570 ns** | **3,990 ns** | **+3,420 ns（×7.0）** |
| 端到端 | 18,030 ns | 20,155 ns | **+2,125 ns（+11.8%）** |
| 单条规则 | — | — | **≈155 ns/条** |

真实性三条证据：①方向与机理一致（T4→T6 是解码完成→风控结束的纯计算段）；②量级合理（22 × 155 ns ≈ 3.4 µs，符合每规则一次因子链求值 + 阈值比较）；③可复现（A 组两轮均 570，B 组 4,150 / 3,830；A 组 P50=570 而 P90=5,540，说明约 10% 委托走更重路径，B 组整体右移）。端到端 +11.8% 与风控段 +3,420 ns 自洽——风控只占端到端约 3%，代码逻辑无异常。

**新判据**：A/B 必须同会话交替、先测空对照再测有规则；跨会话历史数字只能作量级参考，不能作对照基线。T4→T6 含「风控 + 队列等待」，无规则时会被前序积压放大，故要量化规则纯计算成本需以「空风控 vs 有规则」的差值为准（或单笔串行实验）。

## 6. 过程中踩到的配置/环境坑

| # | 坑 | 后果 | 修法 |
|:-:|---|---|---|
| 1 | `ComparisonOperator=4` 实为「等于」 | 规则永不触发（困扰最久） | 用 `2`（大于）；语义表 0`<` 1`<=` 2`>` 3`>=` 4`=` 5`!=` |
| 2 | 阈值真源在 `indicator_parameter` | 改 `factor_parameter` 全白费 | 阈值写 `indicator_parameter` 的 `WarnValue/AlarmValue` |
| 3 | `rule_indicator.xml` 指标 ID 重复 | `Load data error: rule_indicator duplicated` → `risk data not ready, refuse to start`，URC 拒启动 | 合并规则集前按 IndicatorID 去重（16 个唯一指标） |
| 4 | 旧 URC 进程未退净 | `listener port 39142 failed` → 到交易所 0 连接 → 匹配 0% | `pkill -9 -f "urc -n URC_1_101_1[1]"`（方括号自身防自杀） |

## 7. 收尾口径

- 调试日志（`RiskEngine-TMP` 段3 指标值等 3 处）功能验证后**整批删除并重编译**，`grep -c` 归零，工作树无残留空行改动；残留调试日志的二进制不能当交付版本。
- 配置备份：`rule.xml.bak_pre20`、`rule_indicator.xml.bak_pre20`、`risk_cfg_aligned_20261201.tar.gz`；验收基线仍为「20,000 笔 / 匹配 ≈199.99% / 拒单 0 / 三仓 `0 0`」。

## 8. 待办（未完成，供后续接手）

1. 22 条规则**逐条负向测试**（验证每条都能拦）：每轮重启约 2 分钟，22 次约 45 分钟；优化方案是加一条临时「reject 时打印 RuleID」日志，然后每批绑 5 条 + 阈值设 0，5 次重启覆盖全部。
2. 规则集配置**整理成可复用模板**（4 个 XML + 参数说明 + 上面的踩坑清单）。
3. 单笔串行实验量化规则纯计算成本（含/不含 22 条规则的差值），剔除队列等待干扰。
