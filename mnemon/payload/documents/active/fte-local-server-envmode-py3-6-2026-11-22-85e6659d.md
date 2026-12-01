---
id: "85e6659d-9478-4e65-8c66-0aa30af88e13"
title: "FTE 控制台双环境适配（local/server）：envmode 判定、能力矩阵与 py3.6 兼容（2026-11-22）"
description: "交互式控制台从 local-only 扩展为 local+server 双环境：envmode.py 判定与能力矩阵、server 命令统一经 deploy/envctl.sh、actions.py 单点分叉保证 local 零回归、py3.6 ThreadingHTTPServer 与 POSIX locale 两个阻塞缺陷的修法、13 个单测与 server 模式未实机验证的边界、三仓提交。"
status: "active"
created_at: "2026-12-01T11:53:31.022Z"
updated_at: "2026-12-01T11:53:31.022Z"
content_hash: "606af93bf08cb3ff074648b0b2b5b679ef8a813e815dd4f502c9fa0cec644a52"
source_paths:
  - "DYS-FRAMEWORK/fte/test_all/webui/envmode.py"
  - "DYS-FRAMEWORK/fte/test_all/webui/test_envmode.py"
  - "DYS-FRAMEWORK/fte/test_all/webui/actions.py"
  - "DYS-FRAMEWORK/fte/test_all/webui/envprobe.py"
  - "DYS-FRAMEWORK/fte/test_all/webui/server.py"
  - "DYS-FRAMEWORK/fte/test_all/webui/MANUAL.md"
  - "svn_work/01-环境与部署/174_交互控制台双环境适配_20261122.md"
session_ids:
  - "fc6381dc-6970-47b4-b20b-eb487618f258"
memory_body_ids:
  []
---

# FTE 控制台双环境适配（local/server）：envmode 判定、能力矩阵与 py3.6 兼容（2026-11-22）

范围：`gt_trunk/DYS-FRAMEWORK/fte/test_all/webui` 交互式控制台从「只支持本机 docker 环境（local）」扩展为
「local + 远程服务器（server）」双环境可用。原始详版报告在仓库内 `svn_work/01-环境与部署/174_交互控制台双环境适配_20261122.md`（204 行）；
手册 `webui/MANUAL.md` §0.4；知识库 `study/knowledge_base_system/13_FTE测试控制台.md`、`00_现象索引`、`task/task_rule.md` ⑲；
当日工作日志 `work_log/20261122.md`。控制台本身的结构与既有缺陷史见同族文档 3477111d（本机部署与三类静默失败）与 2c2b5ebe（单案例运行/日志页/数据页）。

## 1. 为什么要做

改造前动作全部硬编码 `run_dir/*.sh`（`test_all/*.sh`），隐含「控制台与被测环境同机、且有 docker」的假设；
在没有 docker 的远程服务器上，所有动作静默或不适用。目标：同一份代码在两套环境都能起、都能给出准确的能力边界。

## 2. 设计决策（可复用的核心）

| 决策 | 内容 |
|---|---|
| 新增独立判定模块 | `webui/envmode.py`（约 290 行）：**纯计算、无 IO 副作用、可单测**——判定 + 能力矩阵 + server 命令解析 + 前端摘要 |
| 判定判据与 `envctl.sh` 对齐 | server 判据取自 `isolcpus` 绑核、多 NUMA 节点、是否在容器内等系统特征，与部署脚本 `deploy/envctl.sh` 的判据保持一致，避免「控制台认为 local、脚本认为 server」的错位 |
| server 模式统一走中间层 | server 命令一律 `bash deploy/envctl.sh server <cmd>`，**不直接调 `split_node/*.sh`**：脚本改名或内部重构时控制台无需跟着改，这是「可复用」的落点 |
| 动作分叉只加一处 | `actions.py` 仅新增一个 server 分叉，**local 分支逻辑一字未改**（验证方式：对比改造前后 argv 完全一致） |
| 不支持即显式置灰 | 原为静默失败 → 改为前端置灰 + 悬停原因 + 点击给出正确做法 |

能力矩阵（server 模式）：build / deploy / start / stop / all / allrun = ok；**func、allrun 受限**（依赖 mock_client，位于 42 机器）；
capture 需在 42 执行。local 模式 8 个动作全 ok。

## 3. 顺带修掉的两个「本地根本起不来」缺陷

| # | 现象 | 根因 | 修法 |
|:-:|---|---|---|
| 1 | `No module named BaseHTTPServer` | `ThreadingHTTPServer` 需 py3.7+；容器默认 3.6.7 import 失败后整体落到 py2 兜底分支 | 分层取 HTTPServer：3.6 用 `ThreadingMixIn + HTTPServer` 自建 |
| 2 | `UnicodeDecodeError: ascii codec` | 容器 locale = POSIX，py3.6 的 `open()` 默认 ascii，中文 config 崩溃 | 所有文本读取显式 `encoding='utf-8'` |

结论：双环境适配的实质是**版本差异与 locale 差异必须显式处理，不能靠环境恰好合适**（与 3477111d 记录的同源 ASCII locale 坑一致）。

## 4. 验证（2026-11-22）

| 项 | 结果 |
|---|---|
| py3.7.9 起服务 + `/api/health` | ok：`env_mode=local`、`envctl` 路径正确、8 动作全 ok、`state_ok` |
| py3.6.7 起服务 + `/api/health` | ok（兼容性确认） |
| local 动作 argv 与改造前一致 | ok：`start_all.sh --local --market sh`、`stop_all.sh --market sh`、`run_test.sh --market sh --type func` 三条全对，零回归 |
| `webui/test_envmode.py` | 13/13 通过（含 server+root 拒绝、func/capture 拦截、envctl 路径、summary 形状） |
| **server 模式真实链路** | **未实机验证**——本地造不出「isolcpus + 多 NUMA + 非容器」环境；判定与拦截仅由单测固定，手册标注未验证边界并给出到 49 机器的三步验证法 |

## 5. 排查坑（探针类问题通用）

1. `/api/health` 读不到新字段，误以为改动未生效 → 实为 `_ok()` 把返回体包成 `{"ok":true,"data":...}`，**探针读错层级**。
2. 复用旧端口连到上一个遗留进程、字段全空 → 换独占端口并先 `pkill -9` 再起，避免把旧进程结论当成新代码结论。
3. `docker exec bash -c` 里含 `&` / `$!` 时输出丢失（外层双引号先展开变量）→ 改为在容器内落脚本文件再执行。

## 6. 交付与提交

- 新增：`webui/envmode.py`、`webui/test_envmode.py`；修改：`actions.py`、`envprobe.py`、`server.py`、`diagnose.py`、`static/app.js`、`static/style.css`、`MANUAL.md`。
- 提交：`gt_trunk 2e4c3ed36`、`gt_svn d5804f451`、`gt_sit ef8e4ad93`（三仓上游均 0/0）。
- 体检：路径/章节引用检查 0 问题；py/js 语法 ok。
- 后续可做（未纳入本次范围）：server 模式 func/allrun 需经 SSH 触发 42 上的 mock_client，涉及跨机凭据管理，需单独立项。
