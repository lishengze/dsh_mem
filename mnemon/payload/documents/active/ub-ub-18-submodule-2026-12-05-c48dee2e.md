---
id: "c48dee2e-03ff-41b9-8da1-afa356b73108"
title: "UB 超节点软件栈工作区 ub：三体系落地、18 子仓 submodule 化与推送通道受阻（2026-12-05）"
description: "在 /home/lsz/code/work/ub 建立知识库/复盘/工作规范三体系并把 18 个上游子仓登记为 submodule 的落地记录：三体系构成与相对 gt_trunk 的差异适配、多仓 .gitignore 口径、异地初始化文档、ubs-mem 专题两篇的架构/实现要点，以及 SSH 22 被网关断开、HTTPS 需令牌导致 3 个本地提交仍未推送的实测证据与完成判据。"
status: "active"
created_at: "2026-12-05T14:15:00.458Z"
updated_at: "2026-12-05T14:15:00.458Z"
content_hash: "c795e536cbb078f3eb9a16d7f9c2ece9a3f2b01833015afd38f6c7e82b4151fb"
source_paths:
  - "doc_work/01-架构与部署/002_异地初始化整个工作区_20261205.md"
  - ".gitmodules"
  - ".gitignore"
  - "task/review/check_doc_refs.sh"
  - "task/review/README.md"
  - "task/task_rule.md"
  - "memory/self_evolution.md"
  - "memory/workspace_env.md"
  - "study/knowledge_base_system/00_总纲_知识库索引体系.md"
  - "study/knowledge_base_system/MEMORY.md"
  - "study/ubs-mem/README.md"
  - "study/ubs-mem/01_架构设计分析.md"
  - "study/ubs-mem/02_业务与代码实现分析.md"
  - "work_log/20261205.md"
session_ids:
  - "3fd1b038-f156-40b3-8074-35ef7e59ae12"
memory_body_ids:
  []
---

# UB 超节点软件栈工作区 `ub`：三体系落地、18 子仓 submodule 化与推送受阻（2026-12-05）

> 工作区：`/home/lsz/code/work/ub`（主仓 `ub_study`，origin `git@gitcode.com:lishengze/ub_study.git`）。
> 仓内权威正文：`task/task_rule.md`（规则全本）、`study/knowledge_base_system/MEMORY.md`（知识库索引）、`doc_work/01-架构与部署/002_异地初始化整个工作区_20261205.md`、`work_log/20261205.md`。
> 相关既有文档：`a3bf6283-27f2-42fa-9b31-06fa259a84cb`（本机 git/git-lfs 走 `172.16.0.11:3128` 代理的完整方案与证据）、`c6b211b1-0b3d-4f19-9897-1d7ea08ce511`（trade_trunk 六组件体系落地，本文的移植参照）、`08328407-794a-4cf6-b5be-7719a9ad3a99`（换上游后推送与 `0 0` 核对口径）。

## 1. 现状口径（本次结束时的真实状态）

| 项 | 值 |
|---|---|
| 本地提交 | 3 个：`395ad23`（work_log：推送通道实测结论与待办）、`a48bf31`（ubs-mem 专题两篇 + 修引用检查路径索引）、`3594628`（三体系建立） |
| 受管文件 | 66 个；工作区干净（未提交项 0） |
| 子仓 | 18 个，均以 gitlink 方式登记，`git submodule status` 全部正常并锁定具体 commit（如 `ubs-mem 1.1.1-31-g58cf536`） |
| 上游跟踪 | **未设置**（`fatal: 尚未给分支 'master' 设置上游`）⇒ 从未成功 push |
| 推送 | **未完成**，卡在认证：SSH 22 被网关直接 `Connection: close`，HTTPS 需令牌且远端仓为私有 |

## 2. 三体系构成（体系文件只放主仓，不污染 17 个上游子仓）

| 体系 | 产物 |
|---|---|
| 知识库 | `study/knowledge_base_system/`：`00_总纲`（四层结构 + 6 族 + 分裂阈值）、`00_现象索引_遇到X先查这里.md`（9 组现象 + 历史错误结论表）、`MEMORY.md`（导航 + 核心结论 + 关键路径）、`Prompt.md`（14 步学习路径）、12 篇主题（栈总览 / 组件依赖 / 内存共享借用 / 构建打包 / 部署运行 / 测试 / 编码规范 / 开发环境 / 排障方法论 / 工程纪律 / 文档治理 / 复盘自动化 / 多仓协作） |
| 复盘 | `task/review/`：数据准备、复盘门禁、引用校验、归类校验、导引同步、层级体检、命中统计、冲突标记、门禁安装等 11 个脚本（已按 ub 适配）+ `README.md`；四级复盘 + 成果五转化 + 半自动闭环 |
| 工作规范 | `task/task_rule.md`（五阶段、多轮复查到零修改、验证矩阵、判据集 ⑮~⑳）、`task/task_prompt.md`（六场景 + 复盘触发）、`task/task_upgrade.md` + `memory/self_evolution.md`（自我进化）、`memory/workspace_env.md`（环境事实）、根 `Prompt.md`（入口） |

**相对 gt_trunk 的三处差异适配（可复用的移植口径）**
1. 多仓工作区：体系文件只落主仓，子仓保持上游原状，避免污染开源仓。
2. `svn_work` → `doc_work`（六个类目），因本工作区无 SVN 双轨。
3. 验证矩阵剔除柜台专有项，替换为 UB 相关判据（协议兼容 / 版本配套 / snoop 校验）。

## 3. submodule 化决策

- `.gitmodules` 写入 18 条 `path/url`，全部指向 `https://gitcode.com/openeuler/<repo>.git`：`ham kernel knet libcdma libummu libvirt obmm sysSentry ubctl ubs-comm ubs-engine ubs-io ubs-mem ubs-virt ubturbo ubutils umdk yuanrong`。
- `.gitignore` 改为**不排除**子仓目录（只忽略构建产物、编辑器与运行期生成物）——旧口径把 `ham` 等当忽略对象，`git add` 时提示「根据 .gitignore 而被忽略」，须先纠正忽略规则再登记 gitlink。
- 口径：主仓只跟踪 gitlink 指针，不跟踪子仓内部文件；指针纪律写进异地初始化文档（不 `git add -f` 子仓内容、不在主仓内改子仓文件）。

## 4. 异地初始化（专门文档，201 行）

`doc_work/01-架构与部署/002_异地初始化整个工作区_20261205.md`：clone → 按需 `submodule update --init`（kernel 体积大，建议按需初始化）→ 代理配置 → 同步与指针纪律 → 应急恢复 → **5 条完成判据**。

## 5. ubs-mem 专题两篇（共 1260 行、14 张图，结论均带 `文件:行号`）

| 文档 | 行数 | 关键内容 |
|---|---|---|
| `study/ubs-mem/README.md` | 66 | 索引 + 三条阅读路径 + 维护规则 |
| `study/ubs-mem/01_架构设计分析.md` | 487 | 定位与三个面、五层结构、服务插件框架（`ubsmd` exe + `libubsmd.so` dlopen）、线程模型、三条通道、6 个关键决策含代价、一致性职责切割（服务端只做门禁、一致性在客户端）、三套生命周期、部署顺序（`READY=1` 早于服务就绪）、扩展点、11 条架构风险 |
| `study/ubs-mem/02_业务与代码实现分析.md` | 707 | 35 个 API 落地映射、服务端分发链、region、共享内存全生命周期（**传 memId 不传 fd**）、ownership 本地实现、分布式锁两跳、借用 + cache（默认 **on**，各 5 个）、多节点池命名/创建/发现/交错映射、fork 三段式（含 8 项继承物处置表）、suspend/resume、回收与退避、错误码三段转换、并发锁表、opcode 表、未确认清单 + 10 条实现风险 |

专题规则写入 `00_总纲` §F：新专题建 `study/<专题名>/`，内含 `README.md` 形式索引；专题单篇上限 **800 行**（主知识库仍为 600 行触发拆分），超限按「架构 / 实现 / 数据」拆子篇。

## 6. 推送通道受阻（唯一未完成项）与证据

| 通道 | 实测 | 结论 |
|---|---|---|
| SSH `gitcode.com:22` | 直连 22 不可达；经代理 `CONNECT` 返回 `HTTP/1.1 200 Connection established` 后立即 `kex_exchange_identification: Connection closed by remote host`，网关头 `Via: SWG1-22` | 网关主动切断，非密钥问题（`id_ed25519` 已存在） |
| SSH 443 | 无 SSH 服务 | 不可用 |
| HTTPS | 通道可达，但远端为私有仓（`ls-remote` 也要认证）；`credential.helper=manager-core` 未安装（报 `'credential-manager-core' 不是一个 git 命令`），无 `~/.git-credentials` | 需一次性令牌 |

**完成判据（用户提问「是否已同步」时的回答口径）**：`git rev-parse --abbrev-ref @{u}` 返回 `origin/master` 且 `git status` 显示 up to date，才算真的同步；只有本地提交与干净工作区不足以证明。

**待办（需用户给凭据）**：`git -c http.proxy=http://172.16.0.11:3128 -c credential.helper='' push <HTTPS 地址> master`，推完把远端改回 SSH 形式并 `-u` 设置上游；令牌只用命令行一次性参数，不写入任何配置或文件。

## 7. 顺带修掉的两个工具缺陷（`task/review/check_doc_refs.sh`）

1. `git ls-files` 会**转义中文路径**，导致「裸文件名 → 全路径」索引失效，误报 22 处「引用的路径不存在」（如 `MEMORY.md`、`09_故障排查方法论.md`）。
2. 索引只取「已跟踪」文件时，仓库只入索引了部分文件则索引不完整（`git ls-files` 为空时须回退）。

修法：索引改为「已跟踪 + 未跟踪未忽略」并集，并在 git 索引为空时用 `find` 兜底（跳过 `.git/ build/ 3rdparty/ kernel/`）；裸文件名走 basename→路径映射表。修复后四项自检全绿：`check_doc_placement` / `check_doc_guide` / `check_kb_hierarchy` / `check_doc_refs`（文件 11 个 / 路径引用 188 处 / 章节号引用 11 处 / 问题 0）。

## 8. 可复用教训

- 多仓工作区里，文档校验脚本不能假设「根目录是 git 仓」；`git ls-files` 对中文路径的转义会造出一批假问题，先怀疑工具再改文档。
- 上游子仓数量大时，`kernel` 这类超大仓应在初始化文档中显式标注「按需初始化」，避免一次 clone 拖垮异地环境。
- 换远端/首次推送前先探测：`ls-remote`、`rev-parse --git-dir`、`@{u}` 三连即可区分「未推送」「无上游」「认证失败」。
