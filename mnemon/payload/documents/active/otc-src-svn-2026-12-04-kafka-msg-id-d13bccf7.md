---
id: "d13bccf7-f724-41e7-a5a6-9a2a65825a0d"
title: "otc_src 工作副本 SVN 安全提交流程与 2026-12-04 Kafka MSG_ID 全量同步记录"
description: "otc_src（容器 otc 内 svn 1.7.14、混合版本、614 缺失/7 冲突）下的安全提交操作规程、两处 C++11 变参编译缺陷的既有性证据、Kafka MSG_ID 纳秒唯一标识改动结论，以及 svn update 后全量同步到远程 git 的四种预检与提交号。"
status: "active"
created_at: "2026-12-04T07:32:13.994Z"
updated_at: "2026-12-04T07:32:13.994Z"
content_hash: "ed0938802326831da5e027bdab3b776eae29ed8d4785e7f89130df434aed7736"
source_paths:
  - "otcsrc/core/atom_trade/src/business/trading/per_open_fund_redeem_processor.cpp"
  - "otcsrc/core/atom_trade/src/business/trading/xjb_cash_order_rpt_deal_processor.cpp"
  - "otcsrc/public/comm/kafka_record_forwarder.h"
  - "task/svn_conflict/task_svn.txt"
  - "task/svn_conflict/提交说明_20261204_Kafka_MSG_ID.md"
  - "work_log/20261204.md"
session_ids:
  - "93cd8060-c7de-42c7-b7a9-289e60beddad"
memory_body_ids:
  []
---

# otc_src 工作副本 SVN 安全提交流程与 2026-12-04 全量同步记录

工作副本：宿主机 `/home/lsz/code/work/otc_src`，容器内 `/mnt/work/otc_src`。SVN 客户端**只在 docker 容器 `otc` 内**（`svn 1.7.14`），宿主机侧拿不到真实状态——这是此前多次判断失准的根因，任何 status/diff/commit 都必须先进容器。

## 一、提交流程：三条硬约束都由实测得出

2026-12-04 实测：工作副本版本 76610，**混合版本**（部分文件在 78720），仓库 HEAD 78821，`svn status` 统计 **614 个 `!`（缺失）、132 个 `?`、30 个 `M`、7 个 `C`、2 个 `A`**。这个「脏」程度直接决定操作方式：

| # | 约束 | 依据 |
|---|---|---|
| 1 | **绝不 `svn commit .` 或提交任何目录**，只带显式文件路径 | 614 个 `!` 是「版本化但磁盘不存在」，目录级提交会把它们记成**删除**入库 |
| 2 | **跳过整树 `svn update`**，改为逐文件核对是否需要更新 | 614 缺失 + 7 冲突下整树 update 风险过高 |
| 3 | 冲突路径单独列出，**永不混入正常业务单** | 见第三节清单 |

单笔提交的标准动作序列：进容器 → `svn status <显式文件>` → `svn diff <显式文件>` 逐行确认只有预期差异 → `svn commit -F /tmp/svn_msg_xxx.txt <显式文件>` → 再 `svn status` 核对已无输出。

**是否必须 update 的判据**（不用整树 update 也能得到结论）：对每个待提交文件比较 `svn info` 的 `Revision`（base）与 `Last Changed Rev`。base ≥ 服务端最后修改版本即可直接提交，否则只对该文件做精确 update。

```
kafka_record_forwarder.h             base=78720  LastChg=77815  OK
per_open_fund_redeem_processor.cpp   base=78720  LastChg=78632  OK
xjb_cash_order_rpt_deal_processor.cpp base=78720 LastChg=78629  OK
```

## 二、C++11 变参编译缺陷：两处均为上游入库既有问题

重编 `atom_trade`（`lbm_otc_param` 依赖它，源码 12-02 比产物 `libatom_trade.so` 11-03 新，触发重编）时暴露。两处都与 Kafka 无关，仅为打通编译链路的一行修复；**运行时行为不变**。

1. `per_open_fund_redeem_processor.cpp:833`（持仓不存在报错点）
   `JSTPAtomRaiseException(... "...申请号[%s]", ..., m_ordCtx.k_szApplyNo);` → 末尾改 `.c_str()`。
   `%s` 要 `const char*`，原代码把 `std::string` 对象本身传进 `...`，C++11 下非法（`cannot pass objects of non-trivially-copyable type 'std::string' through '...'`）。
2. `xjb_cash_order_rpt_deal_processor.cpp:157`（`CHECK_BUSINESS` 通过日志）
   格式串只有 1 个 `%c`，却多传整个 `tagxjbCashOrderRptBizParam` 结构体 → 删除多余实参。形态像历史调试参数残留，该实参从未被读取。

**既有性证据**：直接读 SVN pristine（base）内容，两处原样存在同样的 `m_ordCtx.k_szApplyNo)` 与 `m_bizParam.m_cOrderflag, m_bizParam)`。此前未暴露是因为本地 `.so` 一直是旧产物、该模块长期未重编。因此这是可独立成单的 build fix，不必与业务改动绑在一起（业务 KV 提交不要求工程可编译）。

## 三、7 个现存冲突（`C`）与 2 个 `A + C`

不混入任何业务提交，需单独决策：

```
XjbOfcashcodeMapper.xml
otc-ui/src/api/otc/xjb/index.ts
SQL/init/账户/S154.sql  S155.sql  S60.sql  S61.sql  S71.sql
```

另 `S161.sql`、`S162.sql` 为 `A + C`（`local edit, incoming delete upon update`），提交时既不能当新增也不能当修改。

## 四、Kafka 转发 MSG_ID 改动（已入库 r78822）

`otcsrc/public/comm/kafka_record_forwarder.h` 改为**单调递增纳秒**生成消息唯一标识；已提交 r78822（单号 JZJYPT-T202607895）。裸纳秒不可行的三条判据、替换方案、25 项断言证据、边界与未完成项，写在同目录 `提交说明_20261204_Kafka_MSG_ID.md`（该文件不入 SVN，随 git 走）。

## 五、2026-12-04 svn update 后全量同步到远程 git

`svn update` 后工作区 47 个变更（43 `M` + 4 `??`），`git diff --stat` = 2032+/1835−。提交前做了四项检查，顺序可复用：

1. **本地修复是否被 update 冲掉**（最关键）：确认 `:833 .c_str()`、`:157` 单实参、`NextMsgIdNs` 命中 3 处，三处都在。
2. **冲突残留**：无 `.mine` / `.rNNNNN` / `.orig` / `.rej`，即 SVN 侧 7 个冲突没污染树。
3. **大文件与构建产物**：最大 270KB，无 >1MB，无 `.o/.so/build` 混入。
4. **推送前分叉**：先 `fetch` 确认与上游 0 0，再提交。

结果：主提交 `cd45dd87`（47 文件，+2701/−1861，含 37 个上游同步 + 6 个本任务改动 + 4 个新增），补记工作日志 `3747f0ab`，推送后领先/落后 = **0 0**，工作区干净。

**遗留**：SVN 侧那两个 build fix 文件在本次同步时仍是 `M` 未提交（git 里已有、SVN 里没有），需按 `task/svn_conflict/task_svn.txt` 追加区的第 2 笔手动执行。

## 六、可复用教训

1. 混合版本 + 大量缺失文件的工作副本里，**目录级 commit 是最危险的误操作**——一次 `commit .` 就能在仓库里删除几百个文件，且不易回滚。
2. `svn update` 会无提示覆盖本地未提交修改；更新后第一件事是校验关键改动是否还在（grep 具体行），而不是看 status。
3. 变参格式化：`std::string` 必须 `.c_str()`，格式串与实参数量必须一致；这类缺陷在旧 `.so` 下长期潜伏，重编即暴露。
4. 统计数字要闭合后再交付：曾出现「30 个 M = 本次 3 + 已知 17 + ?」，差 10 个是漏看了另一目录，文档里写明「提交后 `svn status | grep -c '^M'` 应为 27」可用于执行时自检。
