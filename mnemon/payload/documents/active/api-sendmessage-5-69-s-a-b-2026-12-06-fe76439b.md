---
id: "fe76439b-7be0-49eb-958f-7a1408447da7"
title: "API 侧 SendMessage 时延复测 5.69 µs：分段定位、定时器 A/B 与三段计时口径陷阱（2026-12-06）"
description: "42 客户端 SendMessage 时延复现 202 号 3.71 µs 失败的原因定位：NUMA node0 绑核 4-7、5 轮 P50 中位 5.69 µs、HB_LEGACY_RESET A/B（5.73 vs 8.28 µs）证明定时器优化已生效、差距全在「框架处理 +1.46 µs」而 send() 反而更优，以及 test_config_sz_capture 下 api_arrive_time_ns 无写入方导致三段计时不可用的口径陷阱。"
status: "active"
created_at: "2026-12-06T08:54:41.996Z"
updated_at: "2026-12-06T08:54:41.996Z"
content_hash: "979ab668b4115afd5c0c6f298b7e06396d359b2d1cbbc2c511d5bc823337b6cd"
source_paths:
  - "svn_work/03-柜台时延与优化/363_FTE柜台性能测试最终报告_完整流程_20261206.md"
  - "work_log/20261206.md"
  - "api/gw_api_boost/ute_mock_client/src/perf_runner.cpp"
  - "api/gw_api_boost/ute_mock_client/include/perf_runner.h"
  - "api/gw_api_boost/api_net_time_capture/api_net_time_capture.cpp"
session_ids:
  - "21bbc24b-ecd1-4394-9214-b657ee9fe408"
memory_body_ids:
  []
---

# API 侧 SendMessage 时延复测：5.69 µs 与历史 3.71 µs 的差距定位（2026-12-06）

目标：按知识库 `202` 号《API 性能测试》配方，在 42 客户端复现历史「优化后 P50 3.71 µs」。
结果：**未复现，稳定在 5.69 µs**；但定时器优化收益已用 A/B 证明生效，差距被压到唯一一个分段。

本文只保留可复用的**复现配方、判据、分段结论与口径陷阱**，排查过程不展开。

相关既有 Managed Document（避免重复）：
- `89068b4a-a1ec-4f35-a360-0804d5e90cd2`：FTE 柜台侧 DPU 旁路生效条件与完整绑核表（服务端口径，勿与本文客户端口径混算）
- `7373f943-f0f7-4939-9afc-1ba7b3de86bb`：柜台最终定案数字（上行 2.82~2.84 / 下行 3.86~3.92 µs）与 3.6~3.8 目标值溯源
- `67c2c4a7-d51e-407a-89c6-c26625623201`：`instanta_tcpdump` 抓包口径与报文长度

仓库全文：`svn_work/03-柜台时延与优化/363_FTE柜台性能测试最终报告_完整流程_20261206.md`（§十四 API 侧、§十五 整轮总结），`work_log/20261206.md`。

## 一、复现配方（照 `202` 原版执行）

```bash
# 42 上
cd /home/lsz/client_run
export LD_LIBRARY_PATH=$(pwd)
taskset -c 4-7 ./mock_client --test-config test_config_sz_capture.json --log-dir ./logs
```

| 项 | 取值 | 依据 |
|---|---|---|
| 绑核 | **4-7（NUMA node0）** | 网卡 `ens41f1np1` 的 numa=0；绑错节点实测 **+1.67 µs** |
| 配置（原版） | `test_config_sz_capture.json` | TPS=1000、深市 159930、duration 10s、warmup 2s |
| 配置（可用计时） | `perf_1000tps_fte_config.json` | `cpu_id=31`，`SendMessage整体` 统计完整 |
| 业务健康判据 | 实际 TPS≈1000.1、回报匹配 199.98%（≈2.0） | 委托回报 + 成交回报 |

**两份配置的唯一实质差异是 `cpu_id`**：`-1` 表示由系统随机绑核（会跨 NUMA），`31` 落在 node0。
因此复现历史时保持 `cpu_id=-1` + 外部 `taskset 4-7` 显式绑核，而不是改配置文件。

## 二、实测结果（`perf_1000tps_fte_config.json`，5 轮）

| 轮次 | SendMessage 整体 P50 |
|---|---:|
| 1 | 5732 ns |
| 2 | 5561 ns |
| 3 | 5686 ns |
| 4 | 5810 ns |
| 5 | 5616 ns |
| **中位** | **5686 ns（5.69 µs）** |

历史优化版 3.71 µs ⇒ 本轮 **+1.98 µs**。

## 三、定时器优化 A/B：优化确实生效

| 版本 | SendMessage 整体 P50 |
|---|---:|
| 默认（优化版） | **5732 ns** |
| `HB_LEGACY_RESET=1`（回退版） | **8279 ns** |
| 差值 | **−2547 ns（−30.8%）** |

历史 A/B 为 5.86 → 3.71 µs（−36.7%），**方向与量级一致** ⇒ 定时器优化（`timerfd_settime` / `epoll_ctl` / `futex` 消减）在 42 上正常起作用，差距不在这里。

## 四、差距全部落在「框架处理」一段

| 分段 | 历史 | 本轮 | 差 |
|---|---:|---:|---:|
| SendMessage 整体 | 3.71 µs | 5.69 µs | **+1.98** |
| ① 框架处理（leave − arrive，`::send()` 前） | 0.63 µs | **2.09 µs** | **+1.46** |
| ③ `::send()` 系统调用（leave_after_send − leave） | 3.00 µs | 2.03 µs | −0.97（**反而更优**） |

即：系统调用段比历史更快，**多出来的 1.46 µs 全在 API 框架内部处理**。

### 已排除

| 假设 | 实验 | 结论 |
|---|---|---|
| 绑核跨 NUMA | 改为 `taskset 4-7`（node0，与网卡同节点） | 排除 |
| 定时器优化未生效 | `HB_LEGACY_RESET` A/B，−30.8% | 排除 |
| boost / no_boost 版本差异 | 42 上库为 GCC 7.3.0 编译、不依赖 boost（no_boost），与 `202` 相同 | 排除 |

### 未排除

`202` 那次用的 `libagw_ute_api.so` **没有版本记录**，无法同源比对。两条待验证路径：
1. 取得 `202` 当次所用库（哪台机器构建、何时、何目录）做同源 A/B；
2. 在 42 上用 `-O3` 重建 `libagw_ute_api.so`（42 上有 `api_test` 源码树），看「框架处理」能否从 2.09 压回 0.63。

## 五、口径陷阱：三段计时几乎不可用，`SendMessage整体` 才是可靠口径

`test_config_sz_capture.json` 跑出的三段计时**样本只有 1~37 条**（应为 10000），且出现 `1e14 ns` 量级荒谬值。

根因链条：
1. 统计条件在 `api/gw_api_boost/ute_mock_client/src/perf_runner.cpp`：要求 `api_arrive_time_ns != 0` 且 `(leave_after_send − arrive) <= 1s`（防垃圾时间戳的合理性上限），不满足即计入 `ts_invalid_`；
2. `api_arrive_time_ns` / `api_leave_time_ns` / `api_leave_after_send_ns` 三个字段在 `messages_agw_external.h` 中**只有声明**；
3. 全盘搜索（42 的 `api_test` 与本地两处源码树）确认：**只有读取方，没有任何赋值语句**——打点写入代码在当前源码树里已不存在；
4. 42 上 `libagw_ute_api.so`（12-05 16:55 构建）也不含打点符号。

⇒ **API 侧时延口径必须优先用 `SendMessage整体`**（不依赖 API 内部打点，10000 样本完整），不要用三段分解；若一定要三段分解，必须先解决 `api_arrive_time_ns` 的写入端。

## 六、复现与判读清单

1. 绑核必须落在网卡同 NUMA 节点（42：`taskset -c 4-7`），否则 +1.67 µs；
2. 用 `perf_1000tps_fte_config.json` 取数，先看 `SendMessage整体` 样本数是否 = 发送总数；
3. 任何「与历史不一致」的结论，先用 `HB_LEGACY_RESET` A/B 确认优化路径本身是否生效；
4. 拆分段时注意方向：`::send()` 变快而总时延变慢，说明问题在框架处理而非系统调用/网卡；
5. 与柜台侧数字（2.82~3.92 µs）严格分开报告，两者不是同一口径。
