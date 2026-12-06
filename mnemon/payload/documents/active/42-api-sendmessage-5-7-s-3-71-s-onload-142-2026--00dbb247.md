---
id: "00dbb247-4c5d-430d-a5f0-f5108bedd158"
title: "42 API SendMessage 5.7 µs 未复现 3.71 µs：库重建/系统调用/Onload/142 配方全排除与双峰分布结论（2026-12-06 续）"
description: "42 客户端 API SendMessage 时延 5.7 µs 未复现历史 3.71 µs 的续轮排查：库重建 A/B 排除、strace 系统调用计数验证定时器优化生效、sendmsg 单次耗时对比、142 隔核配方逐项无效、Onload 实测无收益、Min=1725ns 双峰分布结论与剩余排查方向。"
status: "active"
created_at: "2026-12-06T09:44:06.092Z"
updated_at: "2026-12-06T09:44:06.092Z"
content_hash: "3dac13eaeffaa183807bf8430cd284a7a54299ccd2c1dec6a659394113675f65"
source_paths:
  - "svn_work/03-柜台时延与优化/363_FTE柜台性能测试最终报告_完整流程_20261206.md"
  - "svn_work/02-API侧性能优化/142_42_API性能测试_Onload加速对比_20261117.md"
  - "work_log/20261206.md"
  - "api/gw_api_boost/ute_mock_client/src/perf_runner.cpp"
  - "api/gw_api_boost/ute_mock_client/include/perf_runner.h"
session_ids:
  - "abcf88e6-cafb-4c6a-8bcc-7d76b00ae655"
memory_body_ids:
  []
---

# 42 API SendMessage 5.7 µs 未复现 3.71 µs：续轮排除与双峰结论（2026-12-06）

承接已有 Managed Document `fe76439b-7be0-49eb-958f-7a1408447da7`（该文停在"库版本未同源比对"与"待验证两条路径"）。本文记录这两条路径已执行完毕后的结果、**被推翻的中间判断**，以及剩余唯一有效排查方向。

相关既有 Managed Document（勿重复）：
- `fe76439b-7be0-49eb-958f-7a1408447da7`：复现配方（`taskset -c 4-7`、`test_config_sz_capture.json` / `perf_1000tps_fte_config.json`、业务健康判据）、分段计时口径陷阱、5 轮 P50 中位 5.69 µs
- `32b5a877-f372-4d5b-91df-58643c72c871`：49/42 隔核绑核实况、抓包配对前提
- `89068b4a-a1ec-4f35-a360-0804d5e90cd2`：FTE 柜台侧 DPU 旁路生效条件（服务端口径，勿与客户端口径混算）

仓库全文：`svn_work/03-柜台时延与优化/363_FTE柜台性能测试最终报告_完整流程_20261206.md`（§十六、§十七）、`work_log/20261206.md`（第二十四、二十五节）；历史配方与对照数据：`svn_work/02-API侧性能优化/142_42_API性能测试_Onload加速对比_20261117.md`。

## 一、结论速览

| 项 | 结果 |
|---|---|
| SendMessage P50（本轮多轮） | **5.6~5.8 µs**（中位 ≈5.70），历史定案 3.71 µs |
| 是否复现 | **未复现** |
| 已排除 | 库版本、定时器优化失效、跨 NUMA 绑核、Onload、sysctl/qdisc 低延迟参数、中断合并/IRQ 亲和/环形缓冲、mock 抢核 |
| 决定性新证据 | `Min = 1725 ns`（历史 1775 ns）⇒ **快速路径在本机存在，只是命中率低** |
| 真实形态 | **1.7 µs 与 7 µs 之间的双峰分布**，非"整体慢一档" |
| 剩余方向 | `sendmsg` 返回状态分布（是否频繁 `EAGAIN`、是否等待 socket 可写） |

## 二、方案 2：在 42 上重建 API 库 → 库不是差异来源

```bash
cd /home/lsz/code/api_test/build_42
rm -f gw_api_boost/ute_api/libagw_ute_api.so
make agw_ute_api -j16
```

| 对比 | 大小 | 符号数 | debug 段 | SendMessage P50 |
|---|---:|---:|---:|---:|
| 原库 `/home/lsz/client_run/libagw_ute_api.so`（12-05） | 25.8 MB | 8 351 | 7 | 5 694 ns |
| 重建库（build_42） | 2.8 MB | 6 285 | 0 | **5 635 ns** |

差 59 ns（噪声内）⇒ **库版本/符号表体积不是差异来源**。

可复用要点：
- 现有构建已是 `Release + -O3 -DNDEBUG -std=c++11 -fPIC`（`CMakeCache.txt` 的 `CMAKE_BUILD_TYPE=Release`），**无需再找 LTO 之类配置**。
- `make` 若报"没有规则可制作目标 ute_api"，要用目标名 **`agw_ute_api`**。
- **`make` 显示 `[100%]` 不等于产物更新**：必须比对时间戳；时间戳未变说明目标已最新，需先 `rm -f` 目标 `.so` 再 `make` 才会真正重编。
- 两版库 P50 一致，是排除"库不同源"最快的手段，优先级应高于追查构建机/编译器。

## 三、机制验证：定时器优化确实生效（用系统调用计数，不要用字符串）

`strace -f -c`，10 000 笔：

| 系统调用 | 本轮 | `202` 优化版 | `202` 回退版 |
|---|---:|---:|---:|
| `timerfd_settime` | **24** | 5 | 5 004 |
| `epoll_ctl` | 20 | 7 | 5 005 |
| `futex` | 9 | 13 | 12 814（含 4 269 次等待） |
| `sendmsg` | 10 003 | 5 001 | 5 001 |

⇒ 系统调用层面与历史优化版同量级，**优化没有失效**。

**重要方法论教训（一次假 A/B）**：曾用 `strings <lib> | grep HB_LEGACY_RESET` 判断版本，得到 0 命中即认为"优化版"；但当前库**根本不含该字符串**，导致一次"A/B 有差异"的结论完全是假象。**判定优化是否生效请用 `strace -f -c` 的系统调用计数（`timerfd_settime` 应远小于交易笔数）**，不要依赖环境变量/字符串探针。

## 四、差距定位：`sendmsg` 单次耗时

| 指标 | 本轮 | 历史 |
|---|---:|---:|
| SendMessage P50 | 5 694 ns | 3 709 ns |
| `sendmsg` 单次（strace 口径，含 strace 开销） | **11.2 µs** | 3.0 µs |
| `Min` | 4 928 ns（该轮） | **1 775 ns** |

计时源 `perf_now_ns()` 为 `std::chrono::steady_clock`（`clock_gettime`），**不是额外开销来源**。

## 五、按 `142` 配方逐项照做：仍 5.6~5.8 µs

| 项 | 处理 |
|---|---|
| irqbalance | `systemctl stop irqbalance`（会静默覆盖 IRQ 亲和） |
| 中断合并 | **必须拆开**：`ethtool -C ens41f1np1 adaptive-rx off` + `rx-usecs 0` + `tx-usecs 0`（带 `adaptive-tx` 因 sfc 不支持会整条命令失败且不报错） |
| 环形缓冲 | `ethtool -G ens41f1np1 rx 2048 tx 2048` |
| 32 个 IRQ | 全部绑 cpu4 |
| 客户端 | `taskset -c 4-7`（NUMA node0，与 `ens41f1np1` 同节点） |
| mock 交易所 | 从原 10/13/16/18 挪到 **40-47 并分散到不同核** |
| 系统参数 | `net.ipv4.tcp_low_latency=1`、`qdisc pfifo_fast`（原 `fq_codel`） |

结果仍为 5 774 / 5 617 / 5 765 ns（中位 ≈5 700），**上述环境项全部无效**。

额外发现：mock 线程即使整体在 40-47 内，若**多个线程挤在同一核**（实测 cpu41 达 233%）也会污染结果；需按线程分散（最终 40/41/43 各一）。CPU 已 `performance` 策略、频率 3.8 GHz，非降频问题。

## 六、Onload：能装能用，但对 API 无收益（两次独立验证）

42 网卡为 **Solarflare `sfc`**（固件 `8.0.0.1015`），`/usr/lib64/libonload.so`、`/usr/bin/onload` 均存在。

| 配置 | P50 |
|---|---:|
| 普通 socket | **5 700 ns** |
| `onload --profile=latency` | 7 938 ns（慢 2.2 µs） |

`142`（2026-11-17，已用 `Onloaded(Valid)` 四条硬证据确认 onload 真正生效）：内核栈 3 613 ns vs Onload 3 688 ns（±2%，噪声内）。

⇒ 两次独立验证方向一致：**Onload 对 API 层 `SendMessage` 无收益**。原因：49 侧已开 **DPU 旁路（instanta）**，两端加速栈不兼容（Onload busy-poll 与 instanta 旁路握手模型不同）。**42 侧不应开 Onload**。

## 七、被推翻的判断与最终形态

中间曾判断"42 环境整体慢一档、`sfc` 驱动/固件是根因"，**该判断错误**：
- 驱动/固件从未变过；
- 分散 mock 后出现 **`Min = 1 725 ns`**，与历史 1 775 ns 吻合 ⇒ **快速路径在本机存在**。

最终形态：**双峰分布**（~1.7 µs 与 ~7 µs），说明发送路径存在条件性分支——队列可写性、是否需要拷贝、是否唤醒对端。属于**内核网络栈层面**差异，不是应用配置或绑核能调回的。

## 八、剩余排查方向（唯一有意义的）

查 `sendmsg` 的返回状态分布：是否频繁 `EAGAIN`、是否进入等待 socket 可写路径、发送队列是否短暂满。若确实大量走慢路径，再考虑 `SO_SNDBUF`、`TCP_NODELAY`、阻塞/非阻塞模式、以及 49 侧 DPU 旁路当时的开启状态。

**需要外部线索才能闭合的两项**：`202` 那次测试时 42 上是否做过其他内核层调整（sockopt / 拥塞算法）；当时 49 侧 DPU 旁路是否开启。

## 九、环境变更备份

42 上变更均已备份：`libagw_ute_api.so.bak_20261206_before_rebuild`（同目录）、`/tmp/sysctl_bak.txt`（sysctl 与 qdisc 原值）。
