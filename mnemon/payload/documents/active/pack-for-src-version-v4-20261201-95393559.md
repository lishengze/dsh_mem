---
id: "95393559-4e55-4575-9357-1c1278a87504"
title: "pack_for_src 交付包 VERSION 版本标识（v4-20261201）：覆盖式交付下包自足的判定与四项必做自查"
description: "gt_trunk test/share_test/pack_for_src 新增 VERSION 交付标识：覆盖式交付前提下 11 文件全量包已自足（撤回上轮「缺 4 个依赖头=P0」定级）、VERSION 六节结构、v4 字节基线 124/0/8/78/114、md5 自检与 ABI 自证两条命令、覆盖后四件必做事项与 md5 维护约定；前置审计见 3b0bf2d5。"
status: "active"
created_at: "2026-12-01T04:11:16.128Z"
updated_at: "2026-12-01T04:11:16.128Z"
content_hash: "5b8d5c3b7aaa8aecc4b3365ce855ee873e86d2d278a663fd3faf7f8ad5acc448"
source_paths:
  - "test/share_test/pack_for_src/VERSION"
  - "test/share_test/pack_for_src"
  - "test/share_test/pack_for_src_upgrade/sync_from_fte.sh"
  - "test/share_test/share_util"
  - "DYS-FRAMEWORK/fte/fte/include/share_communication/share_comm_external_message.h"
  - "DYS-FRAMEWORK/fte/test_all/check_wire_abi.sh"
session_ids:
  - "031d7ee3-40b9-4640-b2d2-13573eed8bd0"
memory_body_ids:
  []
---

# pack_for_src VERSION 版本标识与交付自查（v4-20261201）

**一句话**：`test/share_test/pack_for_src` 新增 93 行 `VERSION` 文件（不参与编译、不改任何 `.h/.cpp`），把「版本 + 字节基线 + 文件清单 + 覆盖后必做事项 + 自证命令」固化进交付包；同时**撤回**上一轮「包不自包含＝P0 阻断」的定级——既然交付方式是让客户**解包覆盖**，11 文件全量快照本就足够。

前置审计（11 文件同步性、注释落后 1 行、无门禁覆盖、双包重复）见 [pack_for_src 交付包审计](3b0bf2d5-0425-4b8f-ae8b-28783373f81b)；字节契约语义变更见 [policy_id 改为扩展字段](8c2e87c5-a86e-4234-8edc-0d0c551f6b64)；套件侧 `buffer_len` 口径见 [share_test 升级](98683cb9-f567-47ff-b952-2ebc8a769a36)。

## 1. 定级修正：为什么「包不自包含」不再是 P0

关键前提由用户澄清：**交付形态是把变更文件推给客户端覆盖，而不是让客户首次独立建工程**。

- 包内正好是 `share_communication` 模块全量：`include/` 7 个 `.h` + `src/` 4 个 `.cpp`，与 FTE 源目录真实文件数一致（本地 `share_comm_external_message.h.bak_20261112` 属备份，同步脚本按 `*.bak_*` 排除，正确）。
- 4 个外部依赖头（`logger.h`、`singleton.h`、`bits.h`、`spin_lock.h`）自 **2026-06-30** 起未变，8 个改造相关提交对它们**命中 0**；老客户手上副本继续有效 → 不必进包，也不必在交付说明里强调。
- 因此新客户（首次拿包）才会因缺 4 头编译失败；覆盖式交付的老客户不受影响。真正缺的只是**打包说明**，这就是 `VERSION` 要解决的问题。

判据经验：**先确认交付形态，再给阻断级定级**；「不自包含」在整包初装场景是 P0，在增量覆盖场景只是文档缺失。

## 2. VERSION 六节结构

| 节 | 内容 | 作用 |
|---|---|---|
| 一、结构基线 | 11 项 ABI 常量，明写「数值不符 = 拿到的不是这一版」 | 跨进程字节契约真值 |
| 二、文件清单 | `FILES = 11` + 11 行 `md5  文件名` | 可直接喂 `md5sum -c` |
| 三、外部依赖 | logger/singleton/bits/spin_lock：未变更、沿用旧副本、**不要覆盖** | 阻止客户误拷旧缺口副本 |
| 四、覆盖后 4 件事 | 见第 4 节 | 防静默错单 |
| 五、校验 | 两条可复制命令 | 客户无需读文档即可自证 |
| 六、维护约定 | 生成方式、md5/版本号必须同步更新、与上游 HEAD 的已知差异 | 防后续维护漂移 |

要点：第三节额外说明 `ute_message_manager.h` 里 `ute_singleton.h → singleton.h` 是**刻意适配**（FTE 侧依赖 `global_obj`，策略进程没有），防止维护者当成漏拷去“修”。

## 3. 字节基线（v4）

`sizeof(TradeOrderReq)=124`，`ulStrategyKey@0`，`trade_order_user@8`，`trade_order_info@78`，`policy_id` 绝对偏移 `114`（业务体内 36 + 78）；`TradeOrderUser=70`、`TradeOrderInfo=38`、业务体 `Off/Min/Len = 8/108/116`、尾部 `reserved=8` 恒 0。

包内自证命令实测输出 `124 0 8 78 114`，与 FTE 源侧 `check_wire_abi.sh` 基线一致 → 客户侧自证与服务端自检同源。

## 4. 覆盖后必须做的 4 件事（漏一条可能静默错单）

1. **整目录 11 个文件全量覆盖**，不能只挑 `.h`——`.h` 与 `.cpp` 必须是同一版。
2. **重新编译策略进程**——结构长度变了，不重编等于用旧布局写新通道。
3. **清空 `/dev/shm` 再重启**——旧队列残留旧长度报文会被按新布局解读而错位。
4. **FTE 与策略端同批升级**——新旧混用无任何报错，只表现为字段错乱。

## 5. 校验与维护

- 完整性：`sed -n '/^FILES = 11/,/^$/p' VERSION | grep -E '^  [0-9a-f]{32}  ' | sed 's/^  //' | md5sum -c`（实测 11/11 成功）。
- 结构基线：`printf` 生成探针 + `g++ -std=c++11 -I. /tmp/abi.cpp -o /tmp/abi && /tmp/abi`（实测 `124 0 8 78 114`）。
- 校验命令必须**原样可跑**：本轮曾因 `printf` 单行里未转义 `%` 导致探针生成失败（`/tmp/abi.cpp` 不存在），修正为 `%%zu` 后才通过——写进文档的命令要真跑一遍，不能凭看。
- `pack_for_src` 不被 `CMakeLists.txt` 的 `GLOB *.cpp` 收录，`VERSION` 不会进编译；`git status` 只显示未跟踪文件，源码零改动。
- 维护约定：`sync_from_fte.sh` 只拷入不删除，重跑同步不会删掉 `VERSION`；但**任一源文件变更都会让 md5 清单失效**，必须同步更新 md5 与 `PACK_VERSION`，否则「覆盖是否成功」无法自证。可考虑后续补 `update_version_md5.sh` 自动重算。
- 待办（用户只点了 `pack_for_src`）：`pack_for_src_upgrade/VERSION` 尚未添加；两份包内容目前相同，如需一致直接复制即可。
