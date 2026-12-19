---
id: "ba60e892-962a-4cd5-9e4c-76d1edbdab45"
title: "URC 链三遗留问题修复（ute SIGBUS ABI 不一致、自动重连 timer 空转、CLOCK DST 偏移）与拉抬打压规则上线验证（2026-12-19）"
description: "E2 ute SIGBUS 的 boost ABI 根因、URC 重启后 ute 自动重连（tcp_event_process + timer ec 判断）、CLOCK epoch DST 偏移三处修复，以及新增「拉抬打压」风控规则的配置与 Debug/Info 验证记录。"
status: "active"
created_at: "2026-12-19T01:50:39.562Z"
updated_at: "2026-12-19T01:50:39.562Z"
content_hash: "14344a5b27ed32bbd82547a72a31d9f3a3c037367765a003da8bd6eeace02991"
source_paths:
  - "svn_work/07-URC组件专题/451_三遗留问题修复与风控规则改造验证_20261219.md"
  - "task/task_svn/task_svn.txt"
  - "DYS-FRAMEWORK/urc/urc/src/risk_engine.cpp"
session_ids:
  - "ad3e4cf7-8e07-4c1a-b93b-e887b9f95158"
memory_body_ids:
  []
---

# URC 链三遗留问题修复与拉抬打压规则上线验证（2026-12-19）

> 项目内正式记录：`svn_work/07-URC组件专题/451_三遗留问题修复与风控规则改造验证_20261219.md`（已登记总览、追加 work_log 与 `task/task_svn/task_svn.txt`，trunk 推送 `478c3e02f`；SVN 提交由用户手动执行）。
> 相关 managed 文档：`5b22fb80-fd52-4622-b01e-3be13e51acc9`（`ComparisonOperator` 语义、阈值真源在 `indicator_parameter`、双向验证闭环）、`82ac9c80-1793-47e1-9bb4-8bf9132ee64b`（"0 拒单"定位方法）、`d3748946-8fc4-4fb6-8d09-56bcec6462ed`（Debug 覆盖验证方法与"优化前先做非压力 Debug 轮"约束）。

## 1. E2 类 ute 偶发 SIGBUS（signal 7）——C++ ABI 不一致

- 现象：42 客户端跑 1~2 轮会话后 ute 必崩；gdb 现场 `si_code=1 (BUS_ADRALN)`，`pc=x29=x30=0x23`，栈损坏，崩溃点在 `io_service.poll_one → descriptor_state::do_complete → op->complete → read lambda`。与 137 号「P0-4」同源。
- 根因：ute 以 `-D_GLIBCXX_USE_CXX11_ABI=0` 编译，但静态链接的 `fte/lib/arm/libboost_system.a`、`libboost_date_time.a` 是 ABI=1（cxx11）构建（`nm` 可见 `__cxx11::string`）。跨库返回 `std::string`（如 `error_code::message()`、`system_error::what()`）时 24 字节 string 写进 8 字节槽，踩栈并把返回地址变成 0x23。
- 修复：用 boost 源码加 `cxxflags=-D_GLIBCXX_USE_CXX11_ABI=0` 重编（独立 `--build-dir` 强制全量重编，检查 cxx11 符号=0），备份后替换这两个 `.a`，重新链接并部署 ute。
- 验证：连续 6 轮会话正常，ute 全程存活、无新 coredump。

## 2. URC 重启后 ute 不自动重连 —— 两处叠加

- 根因①：`sz_handler` / `sh_handler` 的 `kEndpointClosed` 分支只 `reset_c_unit` 后 `return`，未调用 `tcp_event_process()`，因此不会重连。
- 根因②（补调用后才暴露）：`tech::timer_handler::async_run` 的 `async_wait` 回调未判断 `ec`。`expires_from_now` 取消上一次 wait 产生 `operation_aborted`，旧回调仍立即执行 connect → 重排/取消/立即回调，1ms 内上千次 connect 的忙循环。
- 修复：两个 handler 的 `kEndpointClosed` 分支补 `tcp_event_process()`；`timer_manager.h` 改为 `if (!ec) tmp();`。
- 验证：停 URC 后 ute 每 3 秒重试 39142/19143（不再空转），URC 恢复后自动 `Connect ok` + `DealLogon`（3 次重启均如此，无人干预）。

## 3. CLOCK epoch 与 URC 差 1 小时 —— `tm_isdst` 未初始化

- 根因：`DateTime::DateToEpoch` 里 `struct tm p;` 未初始化，`strptime` 不设置 `tm_isdst`；残留 `tm_isdst=1` 时 `mktime` 按 DST 减 1 小时（实测 isdst=1 → 1797622701，正确 1797626301）。
- 修复：三处（grc 与 gt 的 `date_time.cpp`、`ute_math.h`）改为 `struct tm p{}; p.tm_isdst = -1;`，重编 `libabf_tech.so`。
- 验证：CLOCK 的 `Send EpochTime` 与 `Msg EpochTime` 完全一致（1797642396630），URC `epoch_le` 正常推进、时间片持续生效。

## 4. 风控规则：新增「拉抬打压」类，总数保持 20 条绑定

数据目录为 121 上的 `/home/lsz/urc_run/data_aligned/`；改动前备份 `*.bak_20261219_pre_lata`。

- 新增指标（`rule_indicator.xml`，共 20 个）：`I001139` = `(F022-F008)/F015`（买入申报价偏离最新成交价）、`I001140` = `(F008-F023)/F015`（卖出申报价偏离），用此前未用的 F022/F023 与 F008 组合。
- 新增规则（`rule.xml`，共 44 条）：`R0106201300`、`R0106301301`，均 `RuleLevel=1`、`RuleStatus=1`、`CtrlTime=5`、`LimitTimes=1`、`RuleSecurityType=0`、`SecurityMonitorMode=2`。
- `indicator_parameter.xml`（共 75 行）：两条新规则各加一行，`ComparisonOperator=2`（`>`，语义见 5b22fb80）、`WarnValue=AlarmValue=1000000000000000`（放行阈值）。
- `account_rule.xml`（保持 20 条）：删除重复绑定 `R0104501269`、`R0105401217`，改绑两条新规则。
- 字段模板要点：`rule.xml` 必有 `InterruptedReason`/`InterruptedReasonID`、`BusinessTypeList`、`CancelCheckFlag` 等字段；`rule_indicator.xml` 字段为 `IndicatorID/IndicatorName/InfixExpression/PostfixExpression/IndicatorDesc/IndicatorUnit/DecimalDigit`。

## 5. 验证记录与坑

- Debug 级别启动（`/tmp/run_scenario.sh` 中 `-l Info` → `-l Debug`，URC 参数 `-n URC_1_101_11 --log-dir $RUN/log/urc_run --domain-server {127.0.0.1:5222}`）加载计数：rule 44、rule_indicator 20、rule_factor 48、account_rule 20、indicator_parameter 75。
- 压力（1000 TPS × 20 s，`client_run/test_config_w0_1000.json`）Debug 日志下：`CheckOrder` = 20000；`PrepareCheckRule` 的 "Check rule id" = 400000 = 20000×20，即每条规则每笔都评估，`R0106201300`/`R0106301301` 各 20006 次；`TimeSliceVerify`/`business got slice #24801` 证明时间片推进；reject/warning/alarm/hit 计数为 0。
- **坑**：Debug 下该轮日志达 970MB，回报匹配降为 196.46%（39292 条），并非拒单；切回 Info 后 3 轮均为 TPS 1000.05 / 20000 笔 / 0 失败 / 39998 回报 / 199.99%。印证 d3748946 的"Debug 轮只做非压力覆盖验证"约束。
- 运维观察：URC 重启后约需 7~9 个轮询轮次才进入 listen（上轮命令会转入后台 job），随后 ute 自动连上 39142/19143；重启 URC 不需人工处理 ute。
- 结束状态：121 上 URC（Info 级、44 条规则/20 条绑定）与 CLOCK 正常，49 上 ute、dse 存活并已连回 121。
