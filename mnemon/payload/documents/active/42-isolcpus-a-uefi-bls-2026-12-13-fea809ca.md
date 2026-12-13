---
id: "fea809ca-d89c-4db5-b857-7e191ba325fd"
title: "42 服务器 isolcpus 隔离实测（方案 A）否证与 UEFI/BLS 内核参数改法（2026-12-13）"
description: "42 上 isolcpus=managed_irq,domain,10-13 + nohz_full + rcu_nocbs 的实测结果（比基线慢 6.6%，已回滚）、L3 污染假设被否证、UEFI+BLS 下 grub 参数真正生效的位置与回滚/恢复口径，以及「3.6~3.8µs 历史基线在所有报告中都不存在」的口径澄清。"
status: "active"
created_at: "2026-12-13T09:42:33.368Z"
updated_at: "2026-12-13T09:42:33.368Z"
content_hash: "1b2eaf553fe7bc5eb742126ceb67a982d2a5328fbab02610bebeece101b804c8"
source_paths:
  - "svn_work/qfii/QFII-11_方案A_isolcpus隔离实测与回滚_20261213.md"
session_ids:
  - "4e1000ed-83a6-4a60-8ccf-d296356c83d2"
memory_body_ids:
  []
---

# 42 服务器 isolcpus 隔离实测（方案 A）与回滚口径

2026-12-13 在 42（mock_client 所在机）上对「用 isolcpus 物理隔离把 api 侧 P50 压回 3.6~3.8µs」这一假设做了完整实验：**配置全部生效，但结果更慢，已完整回滚并恢复现场**。本文记录可复用的实测证据与操作口径，供后续判断是否还有优化空间。

## 1. 结论先行

| 环境 | isolcpus | mock_exch | CPU10 P50 中位 | load |
|---|:-:|:-:|:-:|:-:|
| A 重启前基线 | 无 | 8 个在跑（950 活跃连接） | **4212 ns** | 4.38 |
| B 方案 A（隔离 + 干净 L3） | 10-13 | **0** | **4489 ns**（5 次：4489/4436/4510/4490/4341） | 0.12~0.45 |
| C 回滚后恢复 | 无 | 5 个在跑 | **4332 ns**（3 次：4332/4341/4287） | 1.96~3.64 |

- 方案 A 比基线慢 **277 ns（+6.6%）**；波动仅 +3.9%，不是噪声。
- 两个假设同时被否证：①「isolcpus 能提速」；②「mock_exch 冲刷共享 L3 是主因」——B 环境 mock_exch=0、L3 干净、load 0.32，反而最慢。
- 因此绑核/隔离、调度抢占、L3 竞争都不是当前 P50 的主因；继续在这条线上挖的收益预期很低。

## 2. 为什么隔离会变慢（假设，未单独再验证）

- `isolcpus=managed_irq,domain` 把 10-13 从调度器负载均衡域里摘除，可能打乱了原有 NUMA 亲和与负载分布；
- `nohz_full` 只对**空闲**核有效，满负载核照样有 tick，隔离核在持续压测下拿不到 tickless 收益；
- 与 32b5a877 中 FTE 侧「isolcpus 保留 tick」的经验不冲突但也不可直接外推：42 这次是 domain 隔离 + tickless 全开，口径不同。

## 3. 42 的 grub 坑（最容易白做一轮的地方）

42 是 **UEFI 启动 + BLS 引导**，CentOS 8 / 内核 4.18.0-348.el8 / grub 2.03：

| 项 | 事实 |
|---|---|
| grub.cfg 实际位置 | `/boot/efi/EFI/centos/grub.cfg`（不在 `/boot/grub2/`） |
| `/boot/grub2/grubenv` | 是指向 EFI 分区的**软链接**，不是实体 |
| 内核参数真正生效处 | `grub2-editenv` 写入的 **`kernelopts`**（BLS 菜单项），改了 `/etc/default/grub` **不生效** |
| 正确改法 | ① 备份；② `grub2-editenv <envfile> set kernelopts="... 新参数"`；③ 同步改 `/etc/default/grub` 的 `GRUB_CMDLINE_LINUX`；④ `grub2-mkconfig` 重建 `grub.cfg` 保持两条路径一致（非必需但回滚更干净） |
| 校验 | `cat /proc/cmdline`、`/sys/devices/system/cpu/isolated` |
| 备份/回滚 | `/root/isolcpus_backup_20261213_*`（含 `ROLLBACK.sh`，直接 bash 执行即可恢复 kernelopts） |

改动前确认过：`/dev/ipmi0` 存在（有带外管理，但未装 ipmitool），NetworkManager 管理 ens41f1np1（默认路由），重启后网络可自恢复。

## 4. 重启的真实风险：mock_exch 会永久停服

- 42 上的 `mock_exch_server` **没有 systemd 单元、没有开机自启**，全部是人工 `nohup`/`setsid` 起的；重启即全部消失。
- 重启前实测 8 个进程、950 个活跃连接，其中 2 条来自 49，属 FTE 测试链路。
- 恢复脚本 `/tmp/restore_mockexch.sh`（重启后 bash 执行）：5 个实例 = `mock_exch_sz.xml`、`mock_exch_sz_39144_new.xml`、`mock_exch_sz_39143.xml`、`mock_exch.xml`、`mock_exch_sh.xml --port 38141`；恢复后校验监听端口数与进程。
- 待办性事实：`/tmp` 会被清理，脚本宜落到 `~` 或 svn_work 下长期保存。

## 5. 口径澄清：3.6~3.8µs 没有出处

核查 42 上全部历史报告（`perf_api_report_sz.txt`、`perf_fte_capture_sz*.txt`、`perf_etf_sz_fill_report_sz.txt`、capture 结果目录 `/home/lsz/work_repo/run/ute_mock_client/*`）后确认：**没有任何一份记录出现过 3.6~3.8µs**。这些报告里 `② 提交总耗时` 全是 `1e18` 量级的垃圾值（api 打点字段从未赋值、读到未初始化内存所致，即当轮修掉的缺陷）；capture 报告同样为空/垃圾。

因此：
- 当前 4.2~4.5µs 很可能就是「这套代码 + 这套环境」的真实水平，谈不上「偏高 9%」；
- 若 3.6~3.8µs 来自柜台侧 capture，那是另一条链路（包1→包2），与 api 侧 ② 不可直接比较；
- **可复用教训**：做优化前先确认基线数字的指标名、报告文件与口径，否则整轮实验（如方案 A）可能建立在不存在对照上。`② 提交总耗时` 是 SendMessage **全程且异步**，不含网络往返（49 侧 ping RTT 仅 47µs）。

## 6. 后续若继续调优的方向

- 先拿到 3.6~3.8µs 的确切出处（文件名/指标/工具）；无出处则以 4.2~4.5µs 为基线。
- 往 `process_etf_order` 内部看（组包/序列化/内存拷贝），而不是继续在 CPU 隔离上投入。
- 49 侧现状（供排除法参考）：256 核 aarch64、load 12.7、`dse` 占 1073% CPU、`ute` 占 299%（9 线程）、ute 监听 33002；如需再测，先在 49 侧做绑核/降噪更有意义。

## 7. 相关文档

- `32b5a877-f372-4d5b-91df-58643c72c871`：FTE 隔核绑核与抓包口径（2026-12-05）。其中「isolcpus 保留 tick」「mock_exch 放 io 核 SMT 兄弟」属 FTE/49 侧经验，**不要直接外推到 42**（本文即为反例）。
- `6f401c57-8d12-4362-b3c3-fc200ded16a2`：49/42 环境拓扑与 gt_trunk 编译部署口径。
- `011fffe7-c6dc-4bf5-9bfd-d9a812ac709f`：硬约束——`isolcpus` 不能含 CPU0 且必须配 `rcu_nocbs`。

源文档：`svn_work/qfii/QFII-11_方案A_isolcpus隔离实测与回滚_20261213.md`（164 行，已登记 QFII-11 并推送 trunk）。
