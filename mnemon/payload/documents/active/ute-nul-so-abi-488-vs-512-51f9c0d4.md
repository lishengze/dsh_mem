---
id: "51f9c0d4-af43-4b2d-b318-737c1efcb7dc"
title: "UTE 启动失败双因定因：上场数据末行 NUL 填充 + 部署插件 .so 旧版 ABI（488 vs 512 越界崩溃）"
description: "2026-12-06 在 49 上用完整证据链定位 UTE 启动即退出：数据侧 .bin 末行 NUL 填充导致 share key 查不到，部署侧 dlopen 插件 .so 按旧布局 new(488) 而主程序按 512 访问引发多线程 SIGSEGV；含 DW_AT_byte_size 比对、16KB 日志截断判据与验证三层。"
status: "active"
created_at: "2026-12-06T00:14:11.434Z"
updated_at: "2026-12-06T00:14:11.434Z"
content_hash: "3b5b933915ec2dfe6388aef5d08b2818cece9b5a1c0cd3cae7458b5ef1958b85"
source_paths:
  - "svn_work/04-功能与业务缺陷/01-缺陷排查/350_UTE启动失败两因_数据NUL填充与插件库旧版本_20261206.md"
  - "study/knowledge_base_system/40_部署产物版本一致性_插件so与主程序ABI.md"
  - "study/knowledge_base_system/16_定长字段与协议填充陷阱.md"
  - "DYS-FRAMEWORK/fte/fte/include/data_manager/etf_params_manager.h"
  - "DYS-FRAMEWORK/fte/fte/src/data_manager/etf_params_manager.cpp"
  - "DYS-FRAMEWORK/fte/ftedatainit/src/ftedata_init.cpp"
  - "run_trunk/libutedatainit.so"
  - "work_log/20261206.md"
session_ids:
  - "28442a32-18e3-48d4-8709-67ae6653e350"
memory_body_ids:
  []
---

# UTE 启动失败双因定因（2026-12-06，49 环境，UTE_84_842_21）

两个**互不相关**的缺陷叠加，且都不是代码逻辑错：一个是上场数据，一个是部署产物。数据修好后仍崩，才有第二个问题；第二个问题会把第一个的证据全部掩盖（日志停在 16KB、看起来"日志就写到这"）。

关联既有文档：`18e84e7e-0a12-4783-87a6-790a27c0e6c9`（DYS/DYS-FRAMEWORK 构建部署全景，含 `-D_GLIBCXX_USE_CXX11_ABI` 一类的 ABI 分裂硬坑）、`8edee016-9c0c-4ad7-96a0-73d9a1214998`（SIGBUS 退出期与"旧二进制"判据）。

## 1. 缺陷一：`account_share_ute_<分区>.bin` 末行被 NUL 填充

现象：`account_share_manager` 启动报 `Cannot find key in share_map`，UTE 随即退出；同期多数分区正常。

代码侧为什么"填充方式"决定成败：
- `LoadFundInfo` 走 `common::CopyToArray(...)` → 截断到 `\0` 后**用空格补齐**；
- `LoadAccountShare` 是**裸赋值**，原样保留字节；
- `account_share_manager::Init` 用 `(fund_account_id, branch_id)` 去 `fund_info` 的 map 里查 → **字节不一致就永远查不到**。

数据侧事实：每个分区恰好**只有 1 行**坏，且都是**最后一行**（SZ 159106 / SH 600008，均为合法唯一持仓，不是脏数据）——典型的"另一个追加工具按 C 结构体零填充写入"。

判据（可复用）：
```
按 BinHeader(53B) + context_row_bytes 解析 .bin，
左：b'3406\x00\x00\x00\x00\x00\x00'   右：b'3406      '
比对两侧前 26 字节 key 集合的差集，差集为 0 才算修好
```

修复：备份 `*.bak_nulpad_20261206` 后，**只把字符字段区（偏移 0..72）的 `0x00` 归一为空格，数值字段不动**；同源副本全部要改（本轮覆盖 `run` / `run_trunk` / `run_svn` / `deploy_*` / mock upstream 共 22 个文件）。复扫：坏行 0、key 差集 0。

## 2. 缺陷二：dlopen 插件 `.so` 是旧版，与主程序跨库 ODR 违例

现象：数据修好后进程仍**启动即消失**；日志恒定停在 **16384 字节**且末行截断。

> 判据：日志大小恰为 16KB 整数倍 + 末行截断 = **异常退出丢尾部缓冲**，不要读成"程序就跑到这"。

定位链（每一步都留下硬证据，缺一步就会误判方向）：

| # | 手段 | 结果 | 排除/指向 |
|:-:|---|---|---|
| 1 | `strace -f` | 主线程 `exit_group(0)`，随后多线程 `SIGSEGV`，`si_addr=0x1011` | 指向内存越界而非主动退出 |
| 2 | gdb 跟子进程 | 崩在 `FTE_ETFParamsInfo::InitAccountShareDataVec` 的 `vector<vector<uint8_t>>::resize` | 崩在容器操作，非业务分支 |
| 3 | 打印崩溃对象 | `security_id=159930`、`market_id=102` 正常，**只有最后一个成员的 vector 是垃圾** | 对象真实，问题是**尾部成员越界**（布局不一致） |
| 4 | 量偏移 vs 分配大小 | `sizeof=512`，该成员偏移 **488** | 偏移正好压在对象尾 |
| 5 | `malloc` chunk 头 | `size=0x1f1` → 实际分配 **488** 字节 | 分配方按旧布局 |
| 6 | 全部 `.o` 的 `DW_AT_byte_size` | 10 个 TU 全是 **512** | **排除"目标文件新旧不一"** |
| 7 | `/dev/shm` | 只有 DSE mem_pool 等，无 FTE 数据 | 排除共享内存遗留 |
| 8 | 依赖库符号 + 链接方式 | `ute` 全静态链接，无同名类跨库符号 | 排除多库 ODR，剩余唯一可能=**运行时 dlopen 的插件** |
| 9 | 部署目录 `.so` | `run_trunk/libutedatainit.so` 是 **11-20** 的，`byte_size=488`；构建产物 12-06 03:27 为 512 | **根因确认** |

机理：`FTE_ETFParamsInfo` 由插件库内联的 `GetFTE_ETFParamsInfo()`（头文件内联，`etf_params_manager.h:699`）`new` 出 488 字节，主程序按 512 字节访问；末尾 24 字节落在分配块之外，读到堆里别人的数据（`0x1011`）当容器指针 → `resize` 中析构即崩。**编译和链接都不会报错**，因为违例跨越 dlopen 边界。

修复：备份旧库为 `libutedatainit.so.bak_20261206_old488` → 部署 12-06 03:27 的新库 → 校验 `DW_AT_byte_size = 512`。

## 3. 部署一致性判据（本轮最可复用的一条）

- **不能用文件时间当判据**（拷贝/打包会刷新 mtime，也可能像本轮一样一个旧库混在目录里没人注意）；
- 正确做法：`readelf --debug-dump=info <lib|exe> | grep -A2 'DW_AT_name.*: FTE_ETFParamsInfo'` 比对 `DW_AT_byte_size`，主程序与每个 dlopen 插件必须同值；
- 部署目录里逐个 `.so` 与构建产物做**列表对照**（本轮 8+ 个 `.so` 中只有 1 个旧，说明"目录整体换过"不再是可靠假设）；
- 更彻底：部署脚本收尾加一步 `DW_AT_byte_size` 自校验，不一致直接失败。

## 4. 验证三层（缺一不可）

| 层 | 通过标准（本轮实测值） |
|---|---|
| 进程 | PID 存活超过数分钟（1490192，5m37s+），100% CPU 属忙轮询设计，RSS 1.7 GB |
| 日志 | 已长过 16KB 崩溃点（36KB+），`[error]` 0，`Cannot find key` 0 |
| 业务 | `Connect ok` → TGW `42:39142`/`39143` 两条 **ESTAB**、`Send Logon`、收 `PlatformState`/`TradingSessionStatus` |

仅"进程在"不足以判定修好：本轮两因叠加时，第一个问题修完进程照样立刻消失。

## 5. 遗留可选加固（未实施，待定）

`LoadAccountShare` 侧仍是裸赋值。若像 `LoadFundInfo` 那样统一走 `CopyToArray` 归一化，脏行会被自动兜住而不是报错跳过。属"掩盖输入异常"还是"提升鲁棒性"需业务侧取舍，本轮未动。
