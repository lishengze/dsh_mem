---
id: "01787513-5164-4c1d-b386-b0c80e4a0edd"
title: "gt_sit（SIT_NGTP r88906）CMake 编译尝试：两个上游缺陷与「分支内无 CMake 体系」的硬阻塞（2026-12-06）"
description: "gt_sit r88906 重拉后起编 CMake 的现场记录：构建套件（fte_all、fte/test_all/env.sh）需从 gt_svn 拷入；gw_api_boost/CMakeLists.txt 两处上游缺陷（547 行多余 endif、show_files 定义被注释而 9 处调用仍在）及最小修复；核心硬阻塞是 SIT 分支 fte/ 链只有 Jamroot/Jamfile、无 CMakeLists，附 A 移植 / B bjam / C 确认三种方案与 svn export 信任参数等工具坑。"
status: "active"
created_at: "2026-12-06T14:24:54.459Z"
updated_at: "2026-12-06T14:24:54.459Z"
content_hash: "b4f9c735b1d46bd915847d646c0d2b47936e890cdae24c0b5ed33e7da8ce5a5b"
source_paths:
  - "DYS-FRAMEWORK/fte_all/CMakeLists.txt"
  - "DYS-FRAMEWORK/fte/test_all/env.sh"
  - "DYS-FRAMEWORK/api/gw_api_boost/CMakeLists.txt"
  - "DYS-FRAMEWORK/fte/CMakeLists.txt"
session_ids:
  - "dbab6a31-a6d0-4d40-923d-567544ab9089"
memory_body_ids:
  []
---

# gt_sit（SIT_NGTP r88906）CMake 编译尝试与硬阻塞（2026-12-06）

> 与既有文档的关系：`d2d8435f-21da-4ebb-a207-25a1799cd569`（三仓编译与部署口径）已确立「`fte_all`/`compile_fte_all.sh` 是本地适配资产、不在 SVN 基线」「gt_sit 只有 bjam，需借 gt_svn 的 CMakeLists 补出来」。
> 本文补充该文档未覆盖的 r88906 现场证据：重拉工作副本后构建套件全丢、`gw_api_boost/CMakeLists.txt` 的两处**上游缺陷**、以及 SIT 分支 `fte/` 链条缺 CMakeLists 的硬阻塞与三个候选方案。

## 0. 结论先行

1. gt_sit 重 checkout 到 **r88906（14 091 文件，恢复 SVN 管理）** 后，`fte_all` 构建封装与 `fte/test_all/env.sh` **都不在工作副本里**（前者本地自建、后者 SVN 导出不含），必须从 gt_svn 拷入才能起编。
2. 起编后连续暴露 SIT 分支 `api/gw_api_boost/CMakeLists.txt` 的**两处上游缺陷**（已证实为 r88906 原始内容，非本地污染），均可用「注释掉、不改逻辑」最小修复通过配置。
3. 真正的硬阻塞不在 gw_api_boost，而在 **`fte` 系列目录：SIT r88906 的 `fte/` 只有 `Jamroot`（bjam），`fte/fte` 只有 `Jamfile.v2`，`ftedatainit` 只有 `Jamfile`，且无 `fte/unittest_google/work`**，`fte_all/CMakeLists.txt:203` 的 `add_subdirectory(${DYS_FRAMEWORK_DIR}/fte)` 必然失败。
4. 该现象说明：**SIT 分支比 TRUNK 旧，尚未完成 CMake 改造，长期无人用 CMake 编译**。是否向 SIT 移植 CMake 属决策项（见 §4），与「SVN 分支不擅自加本地优化」原则存在张力。

## 1. 环境与前置动作

| 项 | 内容 |
|---|---|
| 代码位置 | `/home/lsz/code/gt_sit/`（`DYS` + `DYS-FRAMEWORK` 两目录） |
| 版本 | **r88906**，14 091 文件，已恢复 SVN 管理 |
| 旧代码备份 | `/home/lsz/backup_gt_sit_20261206`（约 2.3G） |
| 独立运行环境 | `run_sit/env.sh`（`BRANCH=sit` 自动识别）、`run_sit/etf_test_sz/`（13 数据 + 5 配置副本）、`run_sit/dse_stack/`、`run_sit/domain_server/`，与 trunk/svn 不共享数据 |

**构建套件来源（都从 gt_svn 拷入）**

- `DYS-FRAMEWORK/fte_all/`：`CMakeLists.txt`、`compile_fte_all.sh`、`compile_fte_all_full.sh`、`compile_fte_only.sh`、`build_lsz/`；`svn info` 报 `W155010 找不到节点 …/fte_all` ⇒ **不受 SVN 管理，属本地构建封装，可跨仓复用**。
- `DYS-FRAMEWORK/fte/test_all/`（18 项，含 `env.sh`，8549 字节）：gt_sit 原无该目录，但 `compile_fte_all*.sh` 会读取 `../fte/test_all/env.sh`，缺失即报「未找到公共环境脚本」直接退出。

**env.sh 的两条关键约定**

- `WORK_ROOT` 必须由调用方环境给出（本机 local：`/home/lsz/code/work/gt_test`；本地 docker：`/mnt/work/gt_test`；实际运行取到 `/home/lsz/work_repo`）。
- 分支识别：优先 `FTE_BRANCH=trunk|svn|sit`，否则按仓库路径推断（`gt_trunk→trunk`、`gt_svn→svn`、`gt_sit→sit`）。
- `fte_all/CMakeLists.txt` 用 `${DYS_FRAMEWORK_DIR}` 变量定位子工程，**只要指向 gt_sit 即可复用**，不含分支硬编码。

## 2. 上游缺陷一：`gw_api_boost/CMakeLists.txt:547` 多余 `endif()`

- 现象：`CMake Error at …/api/gw_api_boost/CMakeLists.txt:547 (endif): Flow control statements are not properly nested.`
- 计数：该文件 890 行，`if=34` / `endif=35`；逐行配对显示 `526 if (NOT AGW_UTE_API)` → `532 endif`（depth 归 0）→ **`547 endif` depth=-1**，即第 547 行是多余闭合；外层 `if` 早已被注释，附近的 `install(...)` 整块也是注释态。
- 归因证据：用带信任参数的 `svn export` 取 r88906 干净版（890 行），与工作副本一致（**clean if=34/endif=35，work 同样 34/35**，干净版第 547 行同样是 `endif()`）⇒ **SVN 上游原样缺陷，不是本地备份污染**。
- 修复：注释该行并标注 `# [2026-12-06 修复] 本行 endif() 多余（上游 r88906 缺陷）：外层 if 已被注释，此处无对应 if`；修复后 depth 归 0。

## 3. 上游缺陷二：`show_files()` 定义被注释、9 处调用仍在

- 现象：过 547 行后报 `CMake Error at …:174 (show_files): Unknown CMake command "show_files".`
- 根因：`show_files` 函数定义在 **567 行整段被注释**（`#function(show_files file_list description) … #endfunction()`，同一注释块还含 `get_file_name`），但调用点仍在。
- 调用点（全部为调试打印，不影响构建逻辑）：`261`、`262`、`284`、`285`、`394`、`432`、`433`、`513`、`523`。
- 修复：**注释掉全部调用**（首处带 `# [2026-12-06 修复] show_files 定义在 567 行已被注释（上游 r88906 缺陷），此处调用一并注释；该函数仅调试打印，不影响构建`），共注释 22 行、剩余未注释 0 处。

> 方法论：这两处暴露的是「SIT 分支长期无人用 CMake 编译」，所以遇到 SIT 的 CMake 报错，**先假设是上游陈旧缺陷并用 `svn export` 取干净版对照**，不要先去怀疑自己的工作副本。

## 4. 硬阻塞：SIT 分支没有 CMake 体系（`fte` 链）

`add_subdirectory` 依次卡在：

```
CMake Error at CMakeLists.txt:203 (add_subdirectory):
  The source directory /home/lsz/code/gt_sit/DYS-FRAMEWORK/fte does not contain a CMakeLists.txt file.
```

目录实况对比：

| 目录 | gt_svn | **gt_sit r88906** |
|---|---|---|
| `fte/CMakeLists.txt` | 有（125 行，SVN 原生，r87083 基线即有） | **无**，只有 `Jamroot`、`VersionConfig.json`、`collect_coverage.sh`、`cfg/ credit/ dse/ fte/ ftedatainit/` 等 |
| `fte/fte/CMakeLists.txt` | 有（SVN 原生） | **无**，只有 `Jamfile.v2` |
| `fte/ftedatainit/CMakeLists.txt` | 有（本地补充） | **无**，只有 `Jamfile` |
| `fte/dse/CMakeLists.txt` | 有（SVN 原生） | 有（`dse` 目录结构完整，含 `fte`/`ftedatainit`/`dse`/`ftetool`/`include`/`Jamroot`） |
| `fte/unittest_google/work` | 有 | **无**（gt_svn 的 `fte/CMakeLists.txt` 引用了 `add_subdirectory(unittest_google/work)`） |

即：**gt_svn 的 CMake 链条大多受 SVN 管理，但 SIT 分支的同名位置没有这些文件** ⇒ 只能「移植」而非「复用」。

### 后续候选方案（待定，尚未执行）

| 方案 | 内容 | 主要风险 |
|---|---|---|
| **A（倾向）** | 把 gt_svn 的 `fte/`、`fte/fte/`、`fte/ftedatainit/`、`fte/dse/` 等 CMake 文件移植到 gt_sit | SIT 源码结构可能与 TRUNK 有差异，文件列表不一致会连锁编译失败；且等于**在 SVN 分支上加非上游文件**，与「不擅自加本地优化」原则冲突 |
| **B** | 用 SIT 原生 bjam（`Jamroot` / `Jamfile.v2`）编译 | 49 上 bjam 环境是否完备未知；产物路径与 TRUNK 不同，部署脚本需另写 |
| **C** | 先确认 SIT 分支本就该用 bjam 构建 | 若属实，移植 CMake 反而破坏分支既定构建约定 |

> 口径提醒：若走 A，按 `d2d8435f` 的既有做法，**改动应尽量落在沙箱副本而非 SVN 工作副本**；本轮已直接在工作副本上注释掉两处上游缺陷（可回退，但需在方案确认后统一处理）。

## 5. 工具与环境注意

- 对 `https://10.181.100.115/svn/ldt/Src/...` 直接 `svn export` 会失败：`E230001 Server SSL certificate verification failed: certificate issued for a different hostname`；需带信任参数（非交互 + 信任证书）。
- `svn diff`/`svn cat` 在该工作副本上曾出现「文件似乎不存在 / 返回空」的假象（pristine 副本 checksum `e070f568…`、工作区 34 047 字节均正常）；**判断「上游内容是什么」应使用 `svn export` 导出的干净副本**，勿依赖 `svn cat` 到 stdout 的截断结果。
- 全量同步口径（沿用 `140` 号文档）：gt_sit 无版本控制时用 `svn export --force -r HEAD` 到 `/tmp` 再 `rsync -a --delete --exclude "patch/"`，保留 `patch/` 目录。
