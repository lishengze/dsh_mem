---
id: "18e84e7e-0a12-4783-87a6-790a27c0e6c9"
title: "知识库体系 2026-12-05 升级与 DYS/DYS-FRAMEWORK 构建部署全景结论（含超限大文件推送被拒处置）"
description: "server_11 知识库体系 2026-12-05 升级（总纲/现象索引 46 条/判据 J-022/四道门禁）、DYS 与 DYS-FRAMEWORK 双轨构建相反的主轨道结论与六个硬坑、GitHub 超限大文件推送被拒的处置流程与最终 d08a31cd 同步状态。"
status: "active"
created_at: "2026-12-05T14:23:00.476Z"
updated_at: "2026-12-05T14:23:00.476Z"
content_hash: "297c6729a7676993a69bab97a542a20668d932913cc07fecc7052b506e934584"
source_paths:
  - "study/knowledge_base_system/13_构建部署全景.md"
  - "study/knowledge_base_system/00_现象索引_遇到X先查这里.md"
  - "study/knowledge_base_system/00_总纲_知识库索引体系.md"
  - "study/knowledge_base_system/14_文档库组织与结论演进管理.md"
  - "task/task_rule.md"
  - "task/review/check_doc_refs.allow"
  - "work_log/20261205.md"
  - ".gitignore"
session_ids:
  - "254e683c-8a15-47f9-ab2f-49ea71aab1d7"
memory_body_ids:
  []
---

# 知识库体系 2026-12-05 升级 + 构建部署全景（证据版结论）

工作仓 `server_11`（`git@github.com:lishengze/server_11.git`，分支 `dev`）。2026-12-05 一轮工作
把知识库从「12 篇主题文件 + MEMORY + Prompt」升级为「总纲 / 现象索引 / 判据库 / 复盘门禁」四件套，
并新增构建部署全景文档；同轮完成一次被远端拒绝后的推送修复。

关联文档：`c6b211b1-0b3d-4f19-9897-1d7ea08ce511`（体系首次落地，2026-11-10/11）、
`d2d8435f-21da-4ebb-a207-25a1799cd569`（三仓编译部署口径）、
`82342215-ab6e-48e8-b9c1-89db2bf72ef4`（UTE 的 CMake 本地 / Jamfile.v2 版本化不对称）。

## 1. 本轮新增 / 升级的落点

| 落点 | 作用 |
|---|---|
| `study/knowledge_base_system/00_总纲_知识库索引体系.md` | 索引体系总纲（层级、命名、维护口径） |
| `study/knowledge_base_system/00_现象索引_遇到X先查这里.md` | 现象 → 判据/文档的快速路由，**46 条** |
| `study/knowledge_base_system/13_构建部署全景.md` | 新增，**437 行**，构建/部署全景 + 双轨取证结论 |
| `study/knowledge_base_system/14_文档库组织与结论演进管理.md` | 文档组织与结论演进（旧结论如何被替换而不删除） |
| `task/task_rule.md` 判据库 | J-001~J-022，J-022 = 提交前查单文件体积 |
| `task/review/{auto_review_gate,auto_review_daemon,check_conflict_markers,install_gates_linux,kb_hit_log}.sh` | 四道 pre-commit 门禁：① 文档放置 ② 复盘门禁 ③ 冲突标记/中断状态 ④ 文档引用真实性（阻塞，豁免见 `check_doc_refs.allow`） |

门禁验收：引用检查 15 文件 / 509 处路径引用 / 33 处章节号引用 / 19 处豁免（每条带理由）/ **0 问题**；
`pre-commit` 四道全绿，仅留「缺昨日工作日志」类提醒（提醒不阻塞，判据门禁才是阻塞项）。

## 2. 核心结论：DYS 与 DYS-FRAMEWORK 的主构建轨道方向相反

这是最易误判的一点——两个一级工程的**权威构建系统不是同一个**：

| 工程 | 权威构建 | 依据 |
|---|---|---|
| `DYS-FRAMEWORK` | **CMake**（`b2` 只在 `biz_framework` / `test_support` 保留） | CMake 有完整 `install()`，产物落 `${ATP_RES_ROOT}/{tech,common,biz_framework}` |
| `DYS` | **`b2` / Boost.Build** | CMake 侧 `biz_impl` / `cos_impl` / `ors_impl` / `loginserver` **既无 `target_link_libraries` 也无 `install()`** → 只出中间产物，不可交付 |

推论：**「CMake 编过了」≠「b2 能编过」**，两轨道子工程集合本身漂移（CMake 少 9 个 `business` 库、
多 3 个 exe，另有 3 个业务只有 `Jamfile.v2`）。全仓 140 个 `CMakeLists.txt` + 32 个 `Jamroot`，
**两工程都没有仓库级聚合入口**，不存在「一条命令编全 DYS」。

## 3. 六个硬性坑（均在 `13_构建部署全景.md` §3.4 带行号证据）

1. **ABI 分裂**：DYS 一级工程在 gcc>5 时加 `-D_GLIBCXX_USE_CXX11_ABI=0`（`biz_impl/CMakeLists.txt:23-25`），
   框架侧多处被注释掉 → 混链时 `std::string` 符号不匹配。排查：`nm -D <lib> | grep -c __cxx11` 全套须一致。
2. 无仓库级聚合构建入口（见上）。
3. `IS_ATP_DEV_MODE` 未设时 GLOB 会把带 `BOOST_TEST_MODULE` 的测试源码编进 exe → 多个 `main`。
4. `make clean` 会连带删除 `ATP_RES_ROOT` 里已安装库（`ADDITIONAL_MAKE_CLEAN_FILES` 含安装目录通配）。
5. unittest 链 AMI 根、实际装在 `ATP_RES_ROOT`；`add_test(... COMMAND Test)` 语义错，`ctest` 跑不起来。
6. 双轨子工程集合漂移（见 §2）。

文档内 **12 条未确认项**，优先实测三条：`AMI_RES_ROOT` 与 `ATP_RES_ROOT` 是否同一根（决定 25 个 unittest 能否链接）、
`hare_framework` 两处路径不一致、GW 五个库是否已彻底放弃 CMake 轨（`gw_framework/gw/CMakeLists.txt` 全文 0 处 `install`）。

## 4. 推送被拒的根因与处置（判据 J-022 的来源）

`git push` 被 GitHub `pre-receive hook declined`：

```
remote: error: File TOOLS/rtfa.rar is 374.24 MB; this exceeds GitHub's file size limit of 100.00 MB
remote: error: GH001: Large files detected.
```

**根因**：上一个会话留下的未推送提交里带 5 个大文件——`TOOLS/rtfa.rar`(374 MB)、
`KGBP_TOOLS/KmgwHq{Client,Server}.zip`(82/74 MB)、`KGMS/outside/code/customer_route_plugin/common/kmdb/lib/{x86,arm}/libjstp_memdb.so`(40/26 MB)。
旧 `.gitignore` 只忽略 AMO 安装包与报盘全量包，这几条**从未被忽略**。

**处置顺序（可复用）**：
1. 先建备份分支（`backup-before-repush-20261205`）保留原 HEAD；
2. 确认远端正好是本地 `HEAD~2`（`ls-remote` 比对）→ 可安全重写；
3. `git reset --mixed` 退回远端基线（工作区保留）；
4. 把 5 条路径写入 `.gitignore` 并 `git check-ignore -v` 验证，确认它们回到未跟踪；
5. 重新 `git add`（剔除忽略项）→ 暂存 >20 MB 复查为空 → 提交 → push。
**不要**用 Git LFS 或 `filter-branch`；文件保留在磁盘，只是不再被跟踪。

判据 J-022：提交前查单文件体积（>50 MB 预警、>100 MB 必拒）；已被远端拒收且未推送的内容优先用
`reset --mixed` + 补 `.gitignore` 重做。对应现象已进 `00_现象索引`（`__cxx11` undefined、
`cmake --install` 空操作、多重 `main`、`clean` 后重编全部失败、超大文件入库）。

## 5. 收尾状态（2026-12-05）

- 远端 `dev` = 本地 `dev` = `d08a31cd`（`f4186cd5` 体系升级+代码同步 5865 项 → `d08a31cd` 沉淀 J-022），同步核对 `0 0`，工作区干净。
- `master` 是 `dev` 的祖先（`dev..master` 独有提交 0），**未推送**（推上去只多一条旧状态分支），待用户定夺。
- 备份分支 `backup-before-repush-20261205`（原 `8f3ccb53`）与 `backup-local-20261111-0918` 仍在本地，未擅自删除。
