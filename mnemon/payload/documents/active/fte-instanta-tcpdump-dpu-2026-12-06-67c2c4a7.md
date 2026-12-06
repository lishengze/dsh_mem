---
id: "67c2c4a7-d51e-407a-89c6-c26625623201"
title: "FTE 柜台时延测真值：instanta_tcpdump 抓包口径、报文长度现状与 DPU 旁路/共享内存冲突（2026-12-06）"
description: "FTE 柜台时延测量口径：instanta_tcpdump 完整参数与禁用项、当前报文长度（180/173B，52B ACK 须排除）、AF_PACKET 与硬件时间戳交叉验证得 20 µs 真值、已排除的绑核假设、libinstanta 与 ute_dse 共享内存冲突的三次实验结论、42 客户端 glibc 约束。"
status: "active"
created_at: "2026-12-06T03:54:30.255Z"
updated_at: "2026-12-06T03:54:30.255Z"
content_hash: "23514ae254533a26e5cbb9e3d9566f297dc4ec674606e9bb8f81d23c035d8f79"
source_paths:
  - "svn_work/03-柜台时延与优化/361_API与FTE性能测试完整配方与差距分析_20261206.md"
  - "work_log/20261206.md"
session_ids:
  - "c356dab1-09f1-47d4-95ea-0bcebad04961"
memory_body_ids:
  []
---

# FTE 柜台时延测真值：instanta_tcpdump 抓包口径与 DPU 旁路冲突（2026-12-06）

本文记录一轮以"把柜台内部 20 µs 打回 2.85 µs 基线"为目标的实测中**可复用的口径与约束**：驭数卡自带抓包工具的正确用法、当前报文长度的实际值、两种独立方法的交叉验证结果、已排除的假设，以及 `libinstanta` 与 FTE DSE 共享内存通道的硬冲突。

一次性排查过程（栈反复重启、shm 残留清理）不在此展开。

相关既有 Managed Document：
- `32b5a877-f372-4d5b-91df-58643c72c871`（2026-12-05 复盘：49/42 隔核绑核实况、抓包必须与业务同链路的配对前提、沪深时延口径）
- `7ac70097-2834-4a17-a739-684a773422f2`（2026-12-01 三机复测：instanta 结论随架构版本反转、FTE_NETCARD_TEST 与 exact/fuzzy 配对）
- `2fd7d579-9858-40f7-9e70-2c3fca90669d`（驭数网卡测真实链路时延：时间戳能力边界、AF_PACKET 取不到 TX 硬件戳）
- 仓库全文：`svn_work/03-柜台时延与优化/361_API与FTE性能测试完整配方与差距分析_20261206.md`

## 一、抓包必须用 `instanta_tcpdump`（用户明确纠正）

用户要求：**抓包程序必须使用中科驭数自带的相关功能**，已有现成抓包脚本可参考。

| 工具 | DPU 加速后能否抓到包 |
|---|---|
| `tcpdump` / `fte_perf_capture`（`AF_PACKET`） | ❌ 完全抓不到（识别业务报文 P50 = 0） |
| **`instanta_tcpdump`**（DPU 驱动层抓包） | ✅ 正常 |

**机制**：DPU 直通后数据不经过内核协议栈，`AF_PACKET` 看不到。因此此前基于 `AF_PACKET` 得到的"0 样本"结论不能作为性能判据，必须换工具重测。

### 完整命令与参数依据

```bash
sudo instanta_tcpdump -i swift65f0 -d txrx -N -H -q 0 -w /tmp/cap.cap
```

| 参数 | 必须 | 依据 |
|---|:-:|---|
| `-i swift65f0` | ✅ | 一块驭数卡，包1(RX) 与 包2(TX) 同卡，才能同接口配对 |
| `-d txrx` | ✅ | 收发都抓，单方向会漏一半 |
| `-N` | ✅ | 纳秒精度 pcap |
| `-H` | ✅ | **硬件时间戳**；不带则含内核处理开销（P50 从 2.86 变 5.25） |
| `-q 0` | ✅ | 单队列，一致性最好 |
| `-s 0` | ❌ 禁用 | 本工具会写出 `caplen==0` 的空包 |

采集质量自检必须全 0：`received=N corrupt=0 aborted=0 hw_lost=0 sw_lost=0`。本轮实测 `received=21428 ... hw_lost=0 sw_lost=0` 达标。

## 二、报文长度已与旧记录不同（必须按实测过滤）

旧方案记录的 `包1=128 B / 包2=121 B` 是**旧报文布局**。当前实测：

| 流 | 判据 | 当前长度 |
|---|---|---|
| 包1 API 委托（上行起点） | `dst_port==33002` | **180 B** |
| 登录包（必须排除） | `dst_port==33002` | 1242 B |
| 包2 发交易所（上行终点） | `src_ip==49 且 dst_port∈{39142,39143}` | **173 B**（另有 52 B ACK 必须排除） |
| 包3 交易所回报 | `src_port∈{39142,39143}` | 201 / 164 B |
| 包4 客户端回报（下行终点） | `src_port==33002` | 344 B |
| 心跳 | — | 12 B（被长度过滤掉） |

两个具体陷阱：
- 按旧长度过滤 → **0 样本**。
- 只按端口不过滤 → 把 52 B ACK 配进去，**P50 虚高到 ~28 µs**（实测 20.17 → 28.11）。

另一条：**包2 的源端口不是 33002**，而是 FTE 连 mock 的随机高端口；用 `src_port==33002` 过滤包2 会得 0。

## 三、交叉验证：20 µs 是真实处理时延，不是口径问题

| 测量方法 | 上行 P50 |
|---|---:|
| `AF_PACKET`（`fte_perf_capture`，lo 拓扑） | 20.68 ~ 21.92 µs |
| **`instanta_tcpdump` 硬件时间戳（42→49 物理链路）** | **20.17 µs**（P75 20.59 / P90 21.40 / P99 23.01 / min 16.00） |

两种完全独立的方法给到同一量级，且业务侧健康（发送 10 000 / 回报 19 996 / 匹配 199.96%），结论：**测量口径无误，20 µs 是 FTE 真实处理时延**。做对比时仍须标注环回口径与链路口径，不能直接与 2.85 µs 基线混算。

## 四、已逐项排除的假设

| 假设 | 实验 | 结果 |
|---|---|---|
| io 线程与 IRQ 同核 | io 从 72 改 66 | 21.92 → 20.68 µs，**排除** |
| DSE 线程落在非隔离核（有线程在核 11 / 208） | 整体绑回 node2 `128-191` | 20.17 → 21.35 µs（噪声内），**排除** |

## 五、当前最可疑项：FTE 没走 DPU 旁路，且与 DSE 共享内存通道冲突

查 `/proc/<ute>/maps`：**无 `libinstanta`** —— FTE 一直跑在内核 TCP 栈上。基线 2.85 µs 很可能是在 DPU 旁路下测得的。

三次尝试与结果：

| 尝试 | 现象 |
|---|---|
| 整栈 `LD_PRELOAD=/lib/libinstanta.so` | **domain_server 启动失败**（AMI 二进制不能预加载） |
| 仅 ute 带 preload | `ute_dse shm open failed [File exists]` → `Create external_data_sync failed` |
| 删 `ute_dse*` 后再起 ute（带 preload） | 段能建、0 error、instanta 映射 14~16 个，但卡在 `Waiting consumer init`；单起 DSE 也接不上 |

**结论：`libinstanta` 与 FTE 的 DSE 共享内存通道冲突**，当前无法"DPU 旁路 + DSE 同步"同时开启。两条出路：
1. 向厂商索取"排除 shm 拦截"的开关（类似 `BYPASS_*`）；
2. 在不启 DSE 的场景下单独验证 DPU 旁路收益（最短路径）。

## 六、环境事实

- **客户端必须放在 42**：x86 新构建需要 **glibc ≥ 2.32**，42 上版本更低，现场编的客户端跑不起来；可用的是 42 上**现成可运行**的 `/home/lsz/client_run/mock_client`（本地构建、glibc 兼容，配置已指向 `10.189.111.49:33002`）。
- 42 上 `mock_client` 首次登录超时后会自动重试成功（SZ 登录成功），冒烟验证以"登录成功"为准。
- 恢复可用栈的顺序：`domain_server` + `dse` + `ute`（不带 preload）；判据 `ESTAB=2` 到 42 且 33002 在监听。UTE 建段后 DSE 才能 attach；删 `/dev/shm/ute_dse*` 后 DSE 不会自动重连，须重起 DSE。
- 业务配置对比：`perf_1000tps_bind_config.json` 这批委托几乎全部被拒（回报比 1.0、包2 只有 26 个），不能用于时延出数；`test_config_sz_capture.json` 回报匹配 199.96%，是可用配置。
