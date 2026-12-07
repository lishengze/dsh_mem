---
id: "3d110047-f2d0-4992-98aa-aa0ae874a2e2"
title: "gt_sit 登录失败的字节级根因（定长字段 NUL vs 空格填充）与 dse/agwapi 编译阻塞（2026-12-07）"
description: "gt_sit 分支 SIT 实测取证：fund_info 登录查找失败的根因是 .bin 定长记录以 NUL 填充、登录报文 CopyToArray 以空格填充导致 std::map 字节查找失配，修复为插入/查找双侧归一化；兼记 dse 无法自编的 agwapi 18 处错误、三仓库 md5/inode 独立性与回报池耗尽的连锁后果。"
status: "active"
created_at: "2026-12-07T01:02:48.711Z"
updated_at: "2026-12-07T01:02:48.711Z"
content_hash: "b049f4551f8f7720288abaa12ca4d2e6ce9fe3f9e71faef3476239f586a18a5e"
source_paths:
  - "DYS-FRAMEWORK/fte/src/data/fund_info_manager.cpp"
  - "DYS-FRAMEWORK/fte/include/common/ute_string_util.h"
  - "DYS-FRAMEWORK/fte/include/message/gw_external_message.h"
  - "DYS-FRAMEWORK/fte/src/business/uplink_biz_processor.cpp"
  - "DYS-FRAMEWORK/fte/dse/CMakeLists.txt"
  - "svn_work/03-柜台时延与优化/366_gt_sit分支CMake移植与功能性能复测_20261206.md"
session_ids:
  - "617c898c-ca61-4b68-b365-f0559af38f80"
memory_body_ids:
  []
---

# gt_sit 登录失败：定长字段填充不一致（2026-12-07 实测）

> 背景：gt_sit 分支移植后做功能/性能复测，`DoLogOn` 报 `No fund_data for fund_id … branch_id …`，但日志里明明有该账户的 `fund_info_manager Init … fund_index N` 插入记录。
> 关联文档：`e3defbad-a13b-483d-afdb-df64e78c6be0`（三仓部署隔离改造，run_<分支> 独立目录口径）、`a8dbc49f-635b-4755-8136-5c257da8841d` 与 `5ae98d7d-73b9-4432-b1d8-1f1a28b52256`（gt_sit dse 编译阻塞的另一条根因链）。
> 仓内成文版：`svn_work/03-柜台时延与优化/366_gt_sit分支CMake移植与功能性能复测_20261206.md` §十三–§十五。

## 1. 结论（先给根因）

**同一逻辑字段、两侧填充字节不同 ⇒ `std::map<tuple<...>>` 按字节 memcmp ⇒ 查找必然失败。**

| 侧 | branch_id 实际字节 | 来源 |
|---|---|---|
| 查找 key | `30 30 30 31` + 6×`0x20`（空格） | 登录报文经 `CopyToArray` 空格补齐 |
| 库内 key | `30 30 30 31` + 6×`0x00`（NUL） | `cash_fund_ute_84.bin` 定长记录原样读取 |

fund_account_id（16 字节）两侧完全一致，差异只在 branch 尾部填充。

## 2. 确诊过程（关键：不猜，打原始字节）

1. 先排除对象文件差异：`ute_string_util.h` 的 `CopyToArray` 在 sit/trunk **md5 完全相同**（都是 `std::memset(..., ' ', Size - min)`），"填充假设"一度被推翻。
2. 排除结构体差异：`TradeOrderUser` 的字段/顺序/注释在 sit 与 trunk 一致（仅行号偏移 1）。
3. 排除解码归一化：trunk 与 sit 的 reset/decode 路径同样只做归零。
4. **注入临时诊断**：在 `fund_info_manager::GetData` 打印查询 key 与同 fa 的库内 key 的 hex，重编译实测，一次拿到决定性证据（即上表两行字节）。

> 方法论：对"查找失败但明明插入了"这类问题，直接在查找点打印 key 的原始字节，比逐文件比实现更快收敛；比较实现时先比 md5 再读内容。

## 3. 修复

在加载侧加 `NormalizeFixedKeyField`（截断到首个 NUL 后补空格，与登录报文口径一致），并**同时**用于：

- `fund_info_manager::Init` 中 `fund_map_` 的 `target_map.emplace` 插入 key；
- `target_map` / `fund_map_` 的查找 key（`GetData` 及 `cash_fund_map_` 关联处）。

改动前已备份。修完移除 DIAG 代码，重编 ute 0 error。

**效果**：登录通过，10 000 笔委托下发，SendMessage **P50 = 3 848 ns**（P90 3 977 / Min 956）。

## 4. 遗留缺口（都由 dse 编不出来派生）

- **成交回报率 109.26%**（正常 ≈200%）：日志 `fte_report's capacity should resize`。回报池硬编码 2000（`uplink_biz_processor.cpp` 约 2809 行 create 处），池大小两分支相同，差异在**回收依赖 DSE 消费**；`run_sit/dse` 是 11-20 遗留二进制，与 SIT 的 ABI 464 布局不匹配。
- **连接单元不释放**：第 1 轮正常，第 2 轮起必超时（`Global pool is full`）。SIT 复测必须"重启栈 → 单轮 → 立刻采集"。

## 5. dse 无法自编：agwapi 18 处错误（三个分支都有）

`make` 顺序：171 `gw_api_boost`（agwapi，先失败）→ 203 `fte`（ute 能过）→ 233 `fte/dse`（从未被编译）。`fte/dse/CMakeLists.txt:204` 显式链接 `agwapi`，单独 `make dse` 也连带失败。

错误全部在 `agw_client_impl.cpp`：

| 类别 | 处数 | 内容 |
|---|---:|---|
| 消息结构体字段已不存在 | 11 | `AgwMsgCustLoginResp.fund_account_id` → 已改为重复组 `std::vector<...FundAccountUnit_v1> fund_account_array`；`AgwMsgCustLoginReq` 的 `mac`/`ip` 整体移除 |
| boost 定时器 API 不匹配 | 7 | `basic_waitable_timer`（`std::chrono` 版）调用 `expires_from_now(boost::chrono::milliseconds(...))` |
| 模板连锁 | 1 | `make_shared_object.hpp:254` 同上 |

属上游 API 代码与消息协议不同步。**事实：三个分支从来都没有自己编出来的 dse**——`run_trunk/dse` 等均为 11-20 遗留二进制，`ldd` 指向 `work_atp/.../libagwapi.so`。

## 6. 三仓库独立性核验（逐文件 md5 + inode）

| 组件 | trunk | svn | sit | 判定 |
|---|---|---|---|---|
| `ute` | `58ca6ce8` | `47f80f1a` | `fb62761b` | 三份不同 |
| `libutedatainit.so` | `cc763ce2` | `76ed5f31` | `526a6edf` | 三份不同 |
| `dse` | `61ac95b6` | `61ac95b6` | `61ac95b6` | 内容相同、inode 各自独立（遗留二进制） |
| `domain_server` | `990cf2a8` | `990cf2a8` | `990cf2a8` | 同上 |
| 数据目录 inode | 8322288631 | 7248819245 | 2953460867 | 独立 |
| ABI | 512 | 488 | 464 | 各自对应 |

唯一不满足"完全独立编译"的是 dse，根因即第 5 节的 agwapi，而非部署疏忽。要做完整 SIT 复测，只剩一条路：改掉 `agw_client_impl.cpp` 的字段映射（需确认语义，如登录应答 `fund_account_array` 取 `[0]`）与定时器 API，编出 SIT 自己的 dse——这同时解决"dse 独立性"和"成交回报缺失"两件事。

## 7. 可复用教训

1. 定长字段在不同来源（网络报文 vs 文件记录）填充字节可能不同，`tuple/memcmp` 的 key 必须在插入与查找两侧统一归一化，不能只修一侧。
2. 得出"两分支实现相同"的结论前先比 md5；相同就立刻换方向，别在已排除的假设上加注释。
3. "登录失败"与"回报率异常"可能同源：都可能是下游组件（dse）版本/ABI 不匹配的连锁后果，先确认组件是否真由本分支源码编译。
4. 历史性能数据要标明采集分支；本次发现早前一份"SIT 性能数据"实际采自 trunk，已在文档顶部作废更正。
