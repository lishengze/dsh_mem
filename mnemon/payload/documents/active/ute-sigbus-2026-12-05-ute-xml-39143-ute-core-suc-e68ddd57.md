---
id: "e68ddd57-a73a-46cc-bdd4-e6be58f7b0ed"
title: "UTE 直连复测链路打通后 SIGBUS 定位（2026-12-05）：ute.xml 端点/39143 通道/ute 版本与运行用户四修、core 中 \"Success\" 当返回地址"
description: "2026-12-05 host 直跑（trunk）复测的现场解封结论：四个环境问题的判据与处置、案例 policy_id 与客户端二进制三层同步、SIGBUS 的 core 证据与三条待验证假设、报告 mtime 与\"端口在听≠服务可用\"两条排障教训。"
status: "active"
created_at: "2026-12-05T00:16:40.310Z"
updated_at: "2026-12-05T00:16:40.310Z"
content_hash: "918b1103d2e96d4b05af82ca1f5c2a8063afac6a31176f6775026d842c3d9b4c"
source_paths:
  - "DYS-FRAMEWORK/fte/test_all/etf_test_sz/cfg/ute.xml"
  - "DYS-FRAMEWORK/api/gw_api_boost/ute_mock_client/src/mock_client.cpp"
  - "svn_work/01-环境与部署/340_交互网站复测_51链路打通与SIGBUS定位_20261205.md"
  - "work_log/20261205.md"
session_ids:
  - "d20695f0-fe39-4b9e-8663-e2fdd43ecf32"
memory_body_ids:
  []
---

# 背景

承接 2026-12-01 的阻塞（见 `ebf986e0-03f9-4760-894d-7663e8141612`：直连登录打通但整套 `ec=23`）。本轮在 host 上以 `run_trunk`（BRANCH=trunk）直跑 `mock_client`，目标是把「共享内存 + 旧 API」链路重新跑通并出用例结果。

阶段结论：**配置与环境层已全部打通**（客户端能稳定打出 `UTE 客户登录成功`），阻塞点前移到**登录成功后的 SIGBUS**，性质指向「委托字段增加」引起的结构体/数据布局不一致，而非连接问题。

# 1. 四个已解决的环境问题（判据 → 处置）

| # | 问题 | 现场判据 | 处置 |
|:-:|---|---|---|
| 1 | `ute.xml` 仍指向已被重装的 121 环境 | 日志 `Start connect remote endpoint [10.189.65.121:39142]`、`[…:19143]` | 改为 `10.189.111.42:39142 / :39143`，并修正 `19143` 笔误；改前备份 |
| 2 | 42 环境缺 39143 现货通道 | 42 只监听 39142/39144；`49→42:39143` 不通 | 用 `mock_exch_sz_39143.xml` 另起实例，通道恢复 |
| 3 | `run_trunk/ute` 是 12-01 旧二进制 | 12-01 14:50 / 161,552,784 B | 换成新构建 163,908,928 B，旧版备份为 `ute.bak_20261205` |
| 4 | ute 必须以 `lsz` 运行 | root 启动报 lock `Permission denied` → init 失败 → **静默退出** | 统一以 lsz + `-d` 守护启动 |

补充：`/dev/shm` 残留（`ute_*`、`dse_ute_*`）会导致 ute 卡在 `dse_ute share memory queue attach failed` / `Waiting producer init.`，清理后按 `start_all` 顺序整体重建即可恢复；注意 `/dev/shm/ami_ds_sz` 是**目录**，`rm -f` 会报 `Is a directory`，需 `rm -rf`。

# 2. 「委托字段增加」的三层同步（服务端 / 客户端 / 案例）

字段变更不是单点改动，三层必须一起走，缺一层就表现为登录后崩溃或解析失败：

| 层 | 变更前 | 变更后 |
|---|---|---|
| 案例 `test_cases/**/*.json` | 14 个案例仅 1 个带 `policy_id` | 备份 `test_cases.bak_20261205.tgz` 后扫描 33 个 JSON，按「含 `market_id` + `order_qty` 且缺 `policy_id`」的字段块统一补 `1234`，共补 **24 个**，解析失败 0 |
| `mock_client` | 11-11 02:53 / 4,935,128 B | 12-05 06:44 / 4,994,360 B（备份 `*.bak_20261205`） |
| `libagw_ute_api.so` | 11-11 02:53 / 25,105,768 B | 12-05 06:44 / 24,858,736 B（备份 `*.bak_20261205`） |

口径来源：本地 `gt_trunk` 的 264 号文档「第四节 用例数据与字段变更」。`expected/sz/*.json` 期望文件本轮**未同步**，属未验证项。

# 3. SIGBUS 的定位（核心证据）

现象稳定复现：`TCP 连接建立成功, UTE 客户登录成功` 之后立即 `总线错误（核心已转储）`，`run_test.sh` 行 174，退出码 135；本次未产出报告，脚本保留原退出码并告警。

core 取自 systemd-coredump（`core_pattern = |/usr/lib/systemd/systemd-coredump …`，`coredumpctl` + `gdb` 可用）：

```text
Program terminated with signal SIGBUS, Bus error.
#0  0x0073736563637553 in ?? ()
```

`0x0073736563637553` 的字节序为 `53 75 63 63 65 73 73` = ASCII **"Success"**。即**把字符串常量当成了代码地址跳转**，是内存/结构体布局被写坏的典型形态（越界写覆盖返回地址或函数指针），而非普通空指针。

三条待验证假设（按优先级）：

1. 两端委托结构体尺寸不一致 —— 自检 `sizeof(TradeOrderReq)` 应均为 **108**；
2. 客户端按旧布局写共享内存队列，队列元素大小 ≠ 结构体大小 → 越界写；
3. `expected/*.json` 未随字段升级（本轮只动了 `cases/`）。

收敛顺序：先做两端 sizeof 对比 → 若一致则抓 ute 侧崩溃点（当前只有客户端 core）→ 用 `ute.bak_20261205` + 旧客户端回跑，确认 SIGBUS 是否只存在于新构建。

# 4. 排障教训（可复用）

1. **`run_test.sh` 失败时会保留旧报告**：两次运行 13 个用例耗时一模一样（8019/8029/…ms）才识破读到的是历史结果。判读报告前必须核 mtime，必要时先 `rm -f`。
2. **端口在听 ≠ 服务可用**：33002 一直 LISTEN，但 ute 日志已出现 `IO service thread has been stoped`，实际不处理请求；「假活」只能靠日志尾部判定。
3. **同一端口二次启动会抢绑**：`Listen failed: bind: Address already in use`（`local_port 33002 / unified 35001`）说明旧 ute 未退干净，先清进程再起。
4. **字符级解读崩溃地址**：`gdb` 只给出 `in ?? ()` 时，把地址按 ASCII 拆开往往直接点出被劫持处的来源（本次即 "Success"）。

# 5. 相关记录

- 直连登录宏与 `ec=23` 的前序结论：`ebf986e0-03f9-4760-894d-7663e8141612`
- 端口全链路对照（SHM 无端口、33002/39142/39143 语义）：`008c711d-2f32-4853-ad4d-729bf5339feb`
- ute_dse / dse_ute SPSC 双队列机制：`c2a4915e-4e7b-44f8-afc7-84be6b4b5fec`
