---
id: "6b192b78-10cc-4cb4-997b-7d1df47fa71f"
title: "server_11 工作区 SVN→git 全量同步与 kgbp_te.xml 整文件冲突处置（2026-12-09）"
description: "server_11 工作区把 SVN 更新整体同步到 git 的可复现流程：整文件级冲突的切半+换行归一+锚点回插方法、9 行真实差异自证、.gitignore/权限噪音治理、四道 pre-commit 门禁，以及报价回购报文待重生成的交接项。"
status: "active"
created_at: "2026-12-09T08:58:22.959Z"
updated_at: "2026-12-09T08:58:22.959Z"
content_hash: "41dfe0ceb9cb41e14b9cd0b08c89249c4927411ff569365f46f4cfc9a523b142"
source_paths:
  - "KGBP/KGBP-FRAMEWORK/common_cash/util/buildmsg/kgbp_te.xml"
  - "work_log/20261209.md"
  - ".gitignore"
session_ids:
  - "ec6d0a13-6aeb-4abd-b3ef-fd1de1e84651"
memory_body_ids:
  []
---

# server_11 工作区 SVN→git 全量同步与整文件冲突处置（2026-12-09）

仓库 `server_11`，分支 `dev`，远程 `github.com:lishengze/server_11.git`。上游代码走 SVN，本仓库只作为 git 镜像：`svn update` 后把工作区改动整体提交并推送。

## 一、本次同步规模与提交

- 1453 个文件：1041 新增 / 344 修改 / 48 删除 / 20 重命名，`+140 621 / −12 213` 行。
- 范围：`BOS_XC`（SQL 上场文件、da-framework-v2）、`KGBP`（XDebuger 的 Qt 运行库、业务库与配置）、`DYS` / `DYS-FRAMEWORK`（dxs、biz_impl、msg_parser）。
- 提交：`35ba8f81`（同步 + 冲突处置 + 清理 SVN 冲突副本）→ `f946423f`（工作日志补记 5 条经验）；推送后与远端 `0 0`。
- 记录：`work_log/20261209.md`。

## 二、`kgbp_te.xml` 的整文件对立冲突（核心方法）

`KGBP/KGBP-FRAMEWORK/common_cash/util/buildmsg/kgbp_te.xml` 被 SVN 做成了**整文件级对立**：`<<<<<<< .mine`（本地，LF）… `=======` … `>>>>>>> .r89141`（上游，CRLF），一个 14 853 行文件被切成两半。

可复用处置顺序：

1. 按三个标记切成 `mine.xml` / `theirs.xml` 两份；
2. **先 `tr -d '\r'` 归一换行再 diff**——否则换行差异会让 14 850 行全部显示为差异，完全淹没真实变更（实测 `theirs` 有 7 424 个 CR，`mine` 为 0）；
3. 以**上游内容为准**并统一为 LF，把本地自加的 4 条报文按锚点重新插回；
4. 校验：`xml.etree` 解析通过，且合并后 `git diff` **恰好 9 行**——差异规模等于真实变更量，就是"没夹带全文件换行噪音"的证据。

本地需保留的 4 条报文：`PktRightsIssueOrder` 101401 / `PktRightsIssueCER` 211402（配股认购）、`PktSwapPutbackOrder` 101501 / `PktSwapPutbackCER` 211502（债券转股回售）。

上游本次带来的真实变更（合并后 diff 的 9 行全部是它）：

- `BusinessType` 新增 `PledgeQuoteRepo = 11`（报价回购业务）；
- `RejectReasonCode` 新增 50051~50058 共 8 个报价回购拒绝码（不在交易时间窗 / 非交易日 / 额度不足 / 品种未投放 / 品种不存在 / 要素非法 / 额度校验通讯异常 / 委托落库失败）。

## 三、仓库卫生：三个反复出现的噪音源

| 噪音 | 现象 | 处置 |
|---|---|---|
| SVN 冲突副本被 `git add` 带进历史 | `kgbp_te.xml.{mine,r88919,r89141}`、`load_leaf_layxxx.h.mine` 已跟踪 | 从索引移除（`git rm --cached`），`.gitignore` 加 `*.mine`、`*.rNNNN*` |
| 权限模式漂移 | 94 个文件"0 行差异却显示 M"，实为纯 `100644 => 100755` | 自家文本（study / work_log / task）统一 `chmod 644` + `core.fileMode=false` |
| 只看 `--stat` 会误判"混入构建产物" | `dll / exe / png / xlsx` 出现在变更列表 | 需按顶层目录与来源判断（`KGBP/XDebuger` 是上游入库的运行库，不是本地构建产物） |

注意：`core.fileMode=false` 只让 git 忽略模式位，**不会自动抹掉索引里已记录的 755**，仍需显式 `chmod` 归一。

## 四、门禁（pre-commit，常开）

1. 文档放置：`study` 根目录只允许 `README.md` / `00_*.md`；
2. 复盘门禁：最近日报 >7 天未复盘、或存在未完成待办即阻塞；
3. 冲突标记与中断状态：扫已跟踪/未跟踪文件的 `<<<<<<<`、rebase/merge 中断、detached HEAD；
4. 文档引用真实性：路径引用与章节号引用须真实存在（豁免见 `check_doc_refs.allow`，本次 15 个文件 / 549 处路径 / 34 处章节号 / 19 处豁免 / 0 问题）。

**`git add -A` 会把冲突标记一起提交**——本次差点把带 `<<<<<<<` 的 XML 推上去，是门禁 ③ 拦下的。门禁保持常开是有价值的。

## 五、未完成项（交接）

上游新增的**报价回购报文与拒绝码尚未重生成代码**：`common_cash/util` 下的 `messages_kgbp_te.h` / `msg_map_kgbp_te.cpp` 仍是本地版本。下次编译前需按 XML 重生成并核对，`rights_issue` / `swap_putback` 两个业务库也要重编确认。

## 六、通用教训

- 换行差异会伪装成"整文件重写"：先归一换行，再判断真实差异规模。
- 冲突解决后的**自证方式**是差异行数收敛到真实变更量（本次 9 行），而不是"看起来对了"。
- 提交前先分清三类变更：真实内容 / 纯权限位 / 上游入库的二进制资源。
