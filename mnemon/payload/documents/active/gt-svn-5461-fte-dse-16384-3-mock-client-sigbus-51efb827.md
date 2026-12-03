---
id: "51efb827-9f8b-46f2-a622-052e13c4e3a8"
title: "gt_svn 5461 卡死根因（FTE→DSE 队列 16384/3）与修复复测、mock_client SIGBUS 脚本兜底"
description: "推翻「5461 为环境硬上限」的旧结论：NO_DSE 下 FTE→DSE spsc 队列 16384 槽无消费者、push 纯自旋，16384/3=5461 为容量常数；加丢弃线程补丁后沪深 1000/2000/5000 TPS 六档全量有效、零卡死，并给出全量 P50 口径；含 mock_client 无法重建（API 头不匹配）故在 run_test.sh 按本次报告归一退出码、报告目录与 CRLF 陷阱。"
status: "active"
created_at: "2026-11-04T07:23:02.667Z"
updated_at: "2026-11-04T07:23:02.667Z"
content_hash: "ee588fd8b595928964ff41a763415c98773b9d4e2d7a2c4e1f9107da4553489a"
source_paths:
  - "svn_work/42_gt_svn远程复测报告_20261104.md"
  - "work_log/20261104.md"
  - "patch/patch_03_no_dse_drop_thread.patch"
  - "patch/patch_04_mock_client_exit.patch"
  - "DYS-FRAMEWORK/fte/test_all/run/run_test.sh"
session_ids:
  - "fb7d7a08-cf60-48d4-b1e3-a03e9482e20f"
memory_body_ids:
  []
---

# gt_svn 5461 卡死根因定位与修复复测（2026-11-04）

> 前一轮把「每轮恒定 5461 笔」判为环境硬上限；本轮用 gdb 定位到真实机制：
> **FTE→DSE 队列容量上限**，并已修复、六档压测全部跑满。
> 相关文档：`011fffe7-c6dc-4bf5-9bfd-d9a812ac709f`（上轮复测结果、FTE 停读、同步流程、webui 要点）。

## 一、根因（推翻「环境上限」结论）

卡死的 `ute` 进程只有 6 个线程，唯一业务线程停在：

```
tech::spsc_queue<internal_msg_type,64>::trypush
  <- push
  <- uplink_biz_processor::DealConfirm(...)   uplink_biz_processor.cpp:2194
```

四点组成完整因果链：

1. `push()` 实现是 `while(!trypush(...)){}` —— **纯自旋**，队列满且无消费者即永久空转（表现为「停住」而非「变慢」）。
2. 队列是 FTE→DSE 的 `fte_internal_spsc`，`main.cpp:356` 以 `FTE_DSE_FIFO_LEN=8192` 创建，`create()` 内
   `roundup_pow_of_two(size+1)` → **实际 16384 槽**。
3. `fte/CMakeLists.txt:102` **无条件** `add_definitions(-DNO_DSE)`，但 `#ifndef NO_DSE` 只包住「创建 DSE 通道」一段；
   `DealConfirm` 等 **13 处 `push` 完全没被保护** → 有生产者、无消费者。
4. 每笔委托约产生 3 条 DSE 同步消息（报单、确认、回报）：**16384 ÷ 3 = 5461.3**，
   队列正好在第 5461 笔填满，第 5462 笔起业务线程死等。

因此 5461 是**容量常数**，与吞吐、市场、TPS 无关——数字多年不变正是容量特征。
一般教训：遇到跨环境一致的固定样本数，先查机制，别重复测。

## 二、修复（沙箱补丁，不进线上）

照 gt_trunk 的 `main.cpp` 现成做法原样搬入：`#ifdef NO_DSE` 起一个丢弃线程，`pop` 后调
`recycle_func.release()` 归还对象池（不归还则压测几分钟就报 `No enough memery`）。
补丁留档 `patch/patch_03_no_dse_drop_thread.patch`，**不提交、不推送线上运行分支**。

失败过的替代方案：把丢弃线程空闲等待从 `yield` 改成 100 µs 休眠以省 CPU，
但 100 µs 约排 1 万条/秒，而 5000 TPS × 3 ≈ 1.5 万条/秒，队列会重新填满 → 已改回 `yield`。

## 三、修复后复测（每档独立重启链路）

| 市场 | TPS | 发送 | 匹配 | 样本 | outlier | P50 |
|---|---|---|---|---|---|---|
| 深 | 1000 | 10000 | 10000 | 9999 | 1 | 11.60 µs |
| 深 | 2000 | 20000 | 20000 | 19998 | 2 | 11.47 µs |
| 深 | 5000 | 50000 | 50000 | 49900 | 100 | 10.15 µs |
| 沪 | 1000 | 10000 | 10000 | 9999 | 1 | 13.51 µs |
| 沪 | 2000 | 20000 | 20000 | 19999 | 1 | 13.81 µs |
| 沪 | 5000 | 50000 | 50000 | 49990 | 10 | 12.92 µs |

六档 `发送失败=0`、`套接字丢包=0`、**零卡死**。

**口径变化**：深市 1000 TPS 由 10.44 变 11.60。原 10.44 只统计了前 5461 笔（全在负载初期，样本偏快），
现在的 11.60 是全量 9999 笔，**只有全量值可对外报**。上轮所有只覆盖 5461 笔的档位数字都应视为偏低。

## 四、同一份二进制的功能复测

- 深市 **8/8 通过，退出码 0**（两报告各 4 条全 PASS）。
- 沪市 **11/13**，两条失败均非产品行为，而是用例**取错回报**：
  - `FTE 委托买入测试`：仅 `exec_type` 不符（期望空、实际 1）—— 抓到成交回报，断言却按报单回报写；
  - `FTE 撤单测试`：`cum_qty 期望100/实际0`、`order_status 期望8/实际0` —— 抓到原始报单而非撤单确认。
- 两条都是「取最近一条回报」，回报顺序一变即判错。修法：按 `cl_ord_id` + 回报类型精确匹配（尚未完成）。

## 五、SIGBUS(135) 与 mock_client 无法重建

- 根因：退出阶段全局析构时 API 库后台线程访问已销毁对象，栈被 `"Success"` 覆盖。报告与日志在崩溃前已完整落盘。
- 源码级 `std::_Exit(0)` 补丁已备（两棵树都改，留档 `patch/patch_04_mock_client_exit.patch`）。
- 但本环境的 `ute_mock_client` **无法重建**：源码引用新一代 API 字段（`order_way_ext`、`sh_account_id`、
  `api_leave_after_send_ns`、`api_leave_after_send_ns`），与 gt_svn 树、svnbuild 树的 api 头都不匹配
  —— 现存二进制是另一套更新 API 组合的产物。`ute_mock_client` 是独立工程，不由父工程构建。
- 兜底改在脚本层（`fte/test_all/run/run_test.sh`）：运行前打时间戳标记，只认**本次** `test_report_*.txt`；
  有 `^[FAIL]` 或有失败数 → 保留 135；全部 PASS 且 PASS>0 → 归一为 exit 0，并打印报告路径。
- 通用规则：**退出码 ≠ 测试结论**，mock_client 崩溃但报告全 PASS 时以报告判读。

## 六、工程陷阱

- **报告位置**：不在 `logs_all/`，而在 mock_client 启动参数里的输出目录（本次 `/tmp/mc_func_sz_out/`、
  `/tmp/mc_func_out2/`），日志里会打印 `输出目录: ...` 与 `功能测试报告已保存到: ...`。
  只按默认目录找会得出「没有报告」的错判。
- **CRLF**：Windows 侧编辑的脚本直接上传，远端 `bash` 报 `syntax error near $'in\r'`（exit=126）。
  同步后必须 `sed -i 's/\r$//'` 并 `bash -n` 校验。注意跨平台路径：远端脚本在 `/home/lsz/work_repo/run/`，
  本地在 `D:\code\work\gt_trunk\...`，D 盘路径在远端不存在。
- **每次本地改动后核对部署产物 md5**（`md5sum fte/ute` vs `run/ute`），避免测到旧二进制。

## 七、落地与待办

- 报告补写 §9 收口，工作日志追加；提交 `8bfda0c51`（4 files, +151/−14），推送成功（首次 503，重试第 1 次 OK）。
- 待办优先级：① 沪市两条用例按 `cl_ord_id`+回报类型改断言（唯一无干净结论的功能项）；
  ② 控制台 `capture` 步骤补「先 stop 再 start」；③ mock_client 退出 SIGBUS 的源码补丁待随新版二进制生效；
  ④ 沪市绑核/不绑核同条件对照以解释与 gt_trunk 的 5~10% 差距。
