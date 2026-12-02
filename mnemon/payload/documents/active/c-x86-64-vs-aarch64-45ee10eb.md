---
id: "45ee10eb-95f6-4269-a2f8-68f7818b0d65"
title: "C++ 内存序与无锁队列：x86_64 vs AArch64 实测对照、三坑复现与四层验证"
description: "柜台时延优化项目的内存序知识摘要：HB 模型与六种序的定位、x86 TSO 与 AArch64 的实测指令映射、伪共享/ABA/漏 acquire 的实测结果（含未复现项与原因）、四层验证体系边界，以及与本项目 spsc/mpmc 队列的对照。"
status: "active"
created_at: "2026-12-02T05:38:40.173Z"
updated_at: "2026-12-02T05:38:40.173Z"
content_hash: "d766860e465e483b8daf79032313ec2a47cdd0a0f9a129a4b38e65f637e8eae0"
source_paths:
  - "svn_work/03-柜台时延与优化/266_无锁队列与内存序分析_20261202.md"
  - "svn_work/03-柜台时延与优化/265_FTE上行延时设计分析_20261202.md"
  - "DYS-FRAMEWORK/fte/include/tech/queue/producer_consumer_queue.h"
  - "DYS-FRAMEWORK/fte/include/tech/queue/mpmc_queue.h"
  - "DYS-FRAMEWORK/fte/include/tech/hash_map/mem_pool.h"
session_ids:
  - "2531ca17-302b-4de7-b35e-f4613a61cec0"
memory_body_ids:
  []
---

# C++ 内存序与无锁队列（2026-12-02，03-柜台时延与优化 266）

产出实体文档：`svn_work/03-柜台时延与优化/266_无锁队列与内存序分析_20261202.md`（773 行，已登记 00 导引）。
配套：`265_FTE上行延时设计分析_20261202.md`（分析项目内 spsc/mpmc/mem_pool 的数据结构）。相关既有记录：
DSE↔FTE 共享内存链路 `c2a4915e-4e7b-44f8-afc7-84be6b4b5fec`、1003 静默丢失 `859ea118-22d3-4a54-bd0e-944131326bbc`。

## 1. 模型层要点

- 无锁 bug 多数不是**原子性**错，而是**顺序性**假设错。三者分离：原子性（硬件/指令）、顺序性（内存序）、可见性（缓存一致性）。
- 唯一推理依据是 happens-before：`synchronizes-with` = release 写 ⟷ acquire 读（读到该值）；HB = sequenced-before ∪ synchronizes-with 的传递闭包。串不出 HB 链，就不能断言"我写的 data 对方一定看见"。
- 六种序定位：`relaxed` 只原子不建 HB（计数器/序号）；`acquire` 后不许上移（订阅）；`release` 前不许下移（发布）；`acq_rel`（CAS/fetch_*）；`seq_cst` 额外单一全局总序（多变量不变量、Dekker）；`consume` 实践淘汰。
- 接口约束：`compare_exchange` 的 `failure_order` 不能是 release/acq_rel，且不得强于 success 序；`weak` 必须配循环。
- 判定口诀：**凡是 `relaxed`，都要能一句话说清为什么不需要 HB**；atomic 变量是否承载"另一块数据已就绪"语义 —— 是则必须 release/acquire。

## 2. 编译层实测（关键：不是抄书）

用同一源在两套环境 `-O2` 编译取汇编：`g++ 4.8.5` @ x86_64（容器 otc）、`g++ 12.3.1` @ aarch64（机器 121）。

| 操作 | x86_64 | aarch64 |
|---|---|---|
| relaxed store | `movl` | `str` |
| acquire load | `movl`（**零开销**） | `ldar` |
| release store | `movl` × 2（**零开销**） | `str` + `stlr` |
| seq_cst store | `movl` + **`mfence`** | `stlr`（与 release 同一条指令） |
| seq_cst load | `movl` | `ldar`（与 acquire 同一条指令） |
| acq_rel RMW | `lock xaddl` | 退化 `bl __aarch64_ldadd4_acq_rel`（libatomic 调用） |

结论：x86-64 是 TSO，只允许 Store→Load 一种重排（store buffer 造成），故 release/acquire 免费，seq_cst 只多一道 `mfence`；AArch64 弱序，只有 `relaxed` 免费，release/acquire 必须显式 `stlr/ldar`；ARM 的 RMW 要 `-march=armv8.1-a`（LSE：`ldadd/cas/swpal`）才内联 —— 这是 ARMv8.1 存在的现实理由之一。

三层保证必须分清：语言层（[atomics.order] 的 synchronizes-with）→ **编译层**（`std::atomic` 的编译器屏障，不用 atomic 连 x86 都可能被编译器重排搞坏）→ 硬件层（x86 TSO 四规则 / ARM 的 `stlr` 令其前写先可见、`ldar` 令其后读不提前）。三者区别：`volatile` 不建 HB 也不挡 CPU；`asm volatile("" ::: "memory")` 只挡编译器；`atomic` 全管。

## 3. 三个经典坑：实测数据

1. **伪共享**（两线程各 `fetch_add(relaxed)` 5000 万次）：同缓存行 1144.5 ms / 11.45 ns per op，`alignas(128)` 分离后 286.8 ms / 2.87 ns → **3.99×**；复跑 6.58×。机理是 cache line 在两核间来回搬，把并行线程串行化。**TSan/ASan 报不出来**（不是数据竞争），只能靠 `perf c2c` 与吞吐曲线。项目内更极端：跨核 SPSC 索引 28 440 ns vs 同核 9 ns（≈3160×）。
2. **ABA**（用两个原子标志强制交错，100% 必现）：裸指针 CAS `A→B` 成功，而 head 已走过 `A→B→A` 且 `A->next` 被清空 → 栈污染、head 指向错误节点。加 tag 后同场景 CAS 失败，栈未被污染。结论：无锁链表/栈与引用计数复活高风险；**SPSC 环形队列与票号 MPMC 天然免疫**（索引/票号单调递增不回旧值）——SPSC 一个被低估的优点。
3. **漏 acquire（跨架构实测，最有价值的一条）**：32B 载荷（4 个 64 位字段写同一序号）+ 消费者校验四字段相等，20 万条/轮。
   - x86_64 + g++ 4.8.5：正确序 0/0/0，**错误序（全 relaxed）也 0/0/0** —— "开发机全绿"的物理根源。
   - aarch64 + g++ 12.3.1：正确序 6 轮全 0；错误序 9 轮中 5 轮命中，半成品读次数 `0,2,0,0,6,9,4,1,0`，约 **4.5e-5** —— 正是"偶发、难复现、加日志就消失"的量级。
   - 因此 release/acquire 在弱序架构上是**必要且充分**，不是"保险"；频次与重排窗口/缓存行迁移强相关，非确定性 bug，只能靠跨架构压测暴露。

## 4. 四层验证体系与各自的边界（可直接复用的方法论）

| 层 | 手段 | 能证明 | 不能证明 |
|:-:|---|---|---|
| 1 | 语义论证（HB 推导表） | 设计在内存模型下正确 | 实现是否忠实于设计 |
| 2 | 模型检验（herd7 / lkvs litmus） | 给定模型下**不存在**反例 | 编译产物就是该模型 |
| 3 | 动态检测（TSan） | 运行时真发生过的**非原子**竞争、锁序反转 | **atomic 序写错**、伪共享、ABA、逻辑错 |
| 4 | 实证压测 | 有限轮次内没炸 | 不等于没 bug |

- TSan 判据是 HB 图上是否存在无同步的冲突访问，两个 relaxed 原子本身不构成竞争 → **"TSan 全绿"不能证明无锁队列正确**。
- herd7 的 MP（message passing）litmus：`-model tso` / `-model armv8` 期望 Never；把 `smp_load_acquire` 换成 `READ_ONCE` 则 Sometimes —— 这才是"漏 acquire"的严格证明。
- 压测正确姿势：跨架构、多核/跨 NUMA、足够轮次、多字段互校验、**记录命中率分布而非只报通过**。

## 5. 本项目对照与未做到的事项（诚实边界）

- `spsc_queue.trypush/pop` 逐行论证：写自己索引用 `relaxed`（无需设防）、读对方索引用 `acquire`（必须）、发布用 `release`（否则消费者可能见到索引前进而槽仍是旧值）。这正好解释"x86 开发机测没问题、上 ARM 服务器偶发乱序"的事故形态。
- **未实测项（不允许编造输出）**：TSan 运行时库两机皆缺（`libtsan.so.0.0.0` / `2.0.0`），只写其设计定位；herd7/herdtools7 未安装，litmus 结论标注为"各模型既定结论"；Dekker litmus 用 thread 创建/销毁做 harness（微秒级/轮）20 000 轮未命中重排窗口，如实记录为"harness 太慢，不等于重排不存在"，稳定观察需 herd7/lkvs 或长驻线程+自旋屏障。
- 综上，对外表述的口径：**"不用 TSan 证明无锁队列对（它抓不到内存序写错），而用 HB 语义论证 + herd7 模型检验 + 跨架构压测（x86 全 0 / ARM 4.5e-5 命中）+ 汇编核对。"**

## 6. 复查与门禁

文档历经 11 轮复查（末轮零修改）。门禁三道全绿：`check_doc_placement` 合规、`check_doc_refs` 0 问题（11 文件 / 384 路径引用 / 33 章节引用 / 19 豁免）、`check_doc_guide` 与实物同步。过程中另发现 `280_detect定时器改造_..._20261202.md` 未登记导引，按其自身标题摘要如实补登记一行（未改其内容）。
