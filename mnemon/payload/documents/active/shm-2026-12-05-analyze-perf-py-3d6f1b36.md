---
id: "3d6f1b36-1427-4059-97df-d2670920a7ec"
title: "SHM 通道性能闭环（2026-12-05）：单会话限制根因与 analyze_perf.py 窗口口径修正"
description: "SHM 通道性能闭环记录：ute 单会话（error_code=3）根因与重启即跑规则、analyze_perf.py 旧版缺 --from-line 导致统计窗口混入历史批次从而虚造毫秒长尾、修复后深圳 1000TPS/5000 笔的 P50/P99 基线（排队 1.18µs、出队发送 31.8µs）与「识别样本数==发送笔数」口径判据；是对 d6b90f86 未闭环项的收口。"
status: "active"
created_at: "2026-12-05T02:53:55.631Z"
updated_at: "2026-12-05T02:53:55.631Z"
content_hash: "b33ff062ae143f2a511aea7a72e7e49548d6af5b411e2c61b5ad387e06917fa9"
source_paths:
  - "run_trunk/run_shm_test.sh"
  - "run_trunk/shm_test_client/analyze_perf.py"
  - "DYS-FRAMEWORK/fte/test_all/strategy_test/analyze_perf.py"
  - "run_trunk/log_dse_sz/log_DSE_84_842_21_2026-12-05.log"
  - "svn_work/01-环境与部署/342_交互网站复测总报告_API与SHM双通道_20261205.md"
session_ids:
  - "53236d33-6a3a-4dd4-a64c-0c8489346e62"
memory_body_ids:
  []
---

# SHM 通道性能闭环（2026-12-05）

补完现有文档 `d6b90f86-ba47-4e99-b78a-9887cc77d16f`（SHM 通道入口 + 「性能分析失败」判读 + webui 能力边界）遗留的两个未闭环项：**perf 模式无流量/登录被拒的根因**、**场景②「毫秒级长尾」的真伪**。该文档当时记录的「perf 未闭环」状态自此作废，以本篇为准。

来源文档：`svn_work/01-环境与部署/342_交互网站复测总报告_API与SHM双通道_20261205.md`（第九、十、十二章）；提交 `d4029a191`、`b5d3aae98`、`deb01769d`（trunk，已推送）。

## 1. 根因一：一个 ute 只接受一个登录会话

现象：`run_shm_test.sh --market sz --mode perf` 客户端控制台无输出，rc=0 但无数据；DSE 日志 `TimeTest` 行数不变。

定位链（5 步，可复用）：

| 步 | 观察 | 结论 |
|:-:|---|---|
| 1 | `--mode perf` 控制台无任何输出 | 先别判"没启动"，输出可能只进日志文件 |
| 2 | 直接跑 `shm_test_client --test-config ..._perf_1000.json` → rc=0 | 客户端确实起来了 |
| 3 | 客户端日志 `SHM 登录应答: error_code=3` → `性能测试登录失败` | 登录请求被服务端拒绝 |
| 4 | func / perf 配置的 `login`、`strategy_sys_id`、`ute_name` **完全相同**，func 通、perf 不通 | 差异不在参数，在 ute 运行状态 |
| 5 | 重启 ute 后**立刻**跑 SHM perf → 登录成功、按时发送、回报正常 | 确认：ute 单会话 |

**结论**：API 通道（`mock_client`）跑完后同一个 ute 仍持有该会话，紧接着跑 SHM 必然 `error_code=3`。SHM 性能测试必须在**刚重启的 ute** 上执行。

配套：`pkill` 报 `Operation not permitted` 说明有 root 属主的 ute 残留占住端口，新 ute 不会接管——这类残留必须由 root 清理，lsz 侧重启无效（ute 本体必须以 lsz 启动，见环境铁律第 ① 条）。

## 2. 根因二：「毫秒级长尾」是分析口径造成的假象

现象：场景②（出队到发送）P50 约 29.6~31.8 µs，但均值 570~910 µs、P90 0.8~4.4 ms，看起来像严重长尾。

真实原因：`run_shm_test.sh` 调用的是 `analyze_perf.py ... --from-line $((before+1))`，但 **49 上部署的 `analyze_perf.py` 是旧版，不支持 `--from-line`**（本地仓库版支持）。旧版因此 argparse 立刻失败 → 报告为空 → 脚本每次打印 `WARN: 性能分析失败`；一旦分析成功，它统计的是**当天全部历史批次**的 TimeTest，把批次之间的空闲时间算进延迟，凭空造出毫秒级长尾。

修复：从仓库 `DYS-FRAMEWORK/fte/test_all/strategy_test/analyze_perf.py` 同步到 49 的 `run_trunk/shm_test_client/analyze_perf.py`。

**口径判据（关键）**：报告的「扫描行数 → 识别 TimeTest 行数」必须与**本次发送笔数**精确相等（如 20,027 行扫描 / 5,000 识别 vs 发送 5,000 笔）。不等即窗口错，任何分位数都不可引用。

另注：`run_shm_test.sh` 的成败判据已改为「报告文件生成且非空」而不是分析器退出码——容器 stdout 为 ascii 时脚本打印中文可能抛异常导致误报失败。

## 3. 干净口径下的 SHM 基线（深圳，1000 TPS，5,000 笔）

| 场景 | 样本 | 平均 | P50 | P75 | P90 | P99 | Max | Std |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| ① 共享内存排队（Pop−Push） | 5,000 | 1,221 ns | **1,180** | 1,350 | 1,480 | **1,740** | 3,230 | 186 |
| ② 出队到发送（Send−Pop） | 5,000 | 31,993 ns | **31,795** | 32,860 | 33,821 | **37,041** | 83,440 | 2,132 |

按秒分布平稳：场景① 每秒 P50 1,160~1,235 ns；场景② 每秒 P50 30.8~32.8 µs。**无长尾**，满足低延迟要求。

修正前后对比（说明口径错误的量级）：

| 项 | 错误口径 | 正确口径 |
|---|---|---|
| 场景① P50 | 1,450 ns | 1,180 ns |
| 场景② P50 | 29,620 ns | 31,795 ns |
| 场景② 均值 | 570,738 ns（≈20×P50） | 31,993 ns（≈P50） |
| 场景② P90 | 807,945 ns | 33,821 ns |

独立佐证：DSE 日志 `PushInShareMemoryTime` 行数 40,033 → 45,033（+5,000），与发送笔数精确吻合，证明流量真实进入 DSE。

## 4. 复用要点

1. SHM perf 前先确认 ute 是**新起的**；API 通道跑完必须重启 ute。
2. 任何「分析器报空/报告为 0 样本」先查部署侧二进制/脚本版本（`--from-line` 这类新参数在旧部署上直接 argparse 失败），再查数据。
3. 性能数字的入场券是「识别样本数 == 发送笔数」，不看均值看 P50/P99 + 按秒分布是否平稳。
4. 均值 ≫ P50 但 P99 不高时，优先怀疑统计窗口混入空闲期，而不是真实阻塞。

## 5. 仍未闭环

- SHM **5000 TPS** 档位未取到干净数据（卡在单会话 + root 残留 ute 清理）。
- 上海 ute 启动即退出（5 次，转专项）。
- 撤单 `order_qty=2e8` 抓报文取证。
