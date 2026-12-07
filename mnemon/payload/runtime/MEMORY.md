环境铁律：dse、domain_server 等所有组件的编译、部署、运行、测试一律在 docker 容器（otc）内进行；domain_server 是 AMI 预编译二进制，不需要编译。
§
SVN 代码提交铁律（用户 2026-11-09 明确要求）：**SVN 源码提交只能由用户手动执行**。Agent 可做只读操作（svn status / diff / info / log / update 前的检查、写提交命令到 task_svn.txt），但**绝不自动执行 `svn commit`（及 svn add/revert/delete 等写操作）**。需要在提交前把要提交的文件清单、分组、提交信息、覆盖核对与注意事项整理妥当，交用户手动提交。
§
trade_trunk 仓库纪律（用户 2026-11-11 决定）：① 超过 80 MB 的第三方安装包/依赖与运行期数据（KGBP_TOOLS/AMO安装包.zip 4 GB、报盘全量包、**/AMI/AMI.tar.gz、KGBP/tools/zookeeper/dataDir、Boost 预编译库等）一律写入 .gitignore 不入库，文件保留在磁盘；② 体系文件（task/ memory/ study/ work_log/ Prompt.md）只走 git，不整理 SVN 提交清单（本机未装 svn 命令）；③ origin 已定为 server_11（空仓库），本地 dev 为工作分支，2026-11-11 已推送并与 origin/dev 同步 0 0；④ 旧的 server_10 是 ADK/AAF 知识库的无关历史（1373 文件、12 个同名文件冲突），已不用。
§
DSE 联调关键事实（2026-11-12 实测，gt_trunk/trunk）：① dse "exit=157/170" 根因是 fte/dse/CMakeLists.txt 的 GLOB_RECURSE 把残留 dse/build/ 下 CMake 自检 CompilerIdCXX.cpp 的假 main 链进 exe，顶掉 libaaf.so 的框架 main（自检：nm -D dse | grep -w main 应为 U）；已改为 EXCLUDE REGEX "/build(_cmake)?/"。② dse 必须设 ATP_CFG=<dse.xml 目录>（放 cwd 无效）；ute 必须设 RUN_DIR/UTE_LIB_PATH 指分支目录（run_trunk，env.sh 默认是 ${WORK_ROOT}/run）+ ATP_CFG=$RUN_DIR/etf_test_sh/cfg + ATP_DATA=$RUN_DIR/etf_test_sh。③ 委托被 FTE 拒绝 "order req length 106 too short" 的根因：API gw_head.h 的 TradeOrderReq 缺 policy_id，FTE TradeOrderReqLayout=108 而 API 组包 106；补 uint16 policy_id 后体长 108。已补法后 GW 用例 5/5 PASS。④ dse_deps 需用 ATP 现构建的 libabf_util/biz_msg/tech/msg_proto（旧库缺 26 个 Pkt* vtable），干净重链后 ldd -r 未定义符号=0。
§
本机（lsz 开发机）git 访问 GitHub 走代理的**全局**方案（2026-11-26 落地）：直连 22/443 均不通，只有 HTTP 代理 172.16.0.11:3128 可达，且该代理**只放行 CONNECT 443、拒绝 22**；HTTPS 路线无可用凭据（credential.helper=manager-core 但未安装）。故写入 `~/.ssh/config`（0600，此前无此文件）：`Host github.com` → HostName ssh.github.com / Port 443 / User git / ProxyCommand `corkscrew 172.16.0.11 3128 %h %p` / StrictHostKeyChecking accept-new / ConnectTimeout 15（另有一条同样的 `Host ssh.github.com` 块）。这样所有仓库的 `git@github.com:xxx` URL 无需仓库级配置即可 fetch/push（/home/lsz/code 下 14 个 GitHub 仓库实测可达）。先前在 otc_src 写入的仓库级 core.sshCommand 与 url.insteadOf 已撤销，避免双份配置。临时绕开代理：`ssh -F /dev/null -T git@github.com`。另注：环境变量 HTTP_PROXY 写成 127.16.0.11:3128（笔误，应为 172.16.0.11，不在 ~/.bashrc 等 profile 中，由会话注入），HTTPS_PROXY 正确。
§
git-lfs 的代理坑（2026-11-26 在 gt_trunk 实测）：git-lfs **不读** `~/.ssh/config`，它自己发 HTTPS 到 lfs.githubusercontent 的 `https://lfs.github.com/<owner>/<repo>/locks/verify`（push 时必调，因 lfs.locksverify 默认 true），因此必须配 HTTP 代理。`~/.gitconfig` 全局 `http.proxy` 会被 git-lfs 继承（实测：清空所有 *_PROXY 环境变量后仍连通）。真正的元凶是环境变量 `HTTP_PROXY=http://127.16.0.11:3128`（把 172 误打成 127，`127.16.0.11` 是回环段 → connection refused）；`HTTPS_PROXY` 是对的。已执行 `git config --global http.proxy http://172.16.0.11:3128`（原 ~/.gitconfig 备份为 .gitconfig.bak.20261126），此后环境变量对错都不影响 git/lfs。备选兜底：`git config --global lfs.locksverify false`（本机全部仓库 lfs 跟踪文件数=0，关闭无副作用）；或 `git lfs install --skip` 不装 lfs filter。代理环境变量不在 ~/.bashrc/.profile 中，是 IDE/桌面会话注入的。
§
用户要求：所有测试改动、上场数据修改前必须先做备份，再进入下一步；验证结论不被"看似通过"的压测结果替代（如规则未真正加载时拒单为 0 只是假象）。
§
GT 性能复测铁律（2026-11-17 定案）：客户端绑核必须与发包网卡同 NUMA 节点——42 上网卡 ens41f1np1 在 node0（核 0-19,40-59），绑到 node1 的 60-63 会让每笔委托多付 +1.1µs（+30%）。受控 ≠ 挑最安静的核。
§
GT 压测数据可信度判据：回报数/委托数 恰为 1.0 = 全部被拒（如一比一拒绝回报），正常应 ≈2.0（委托回报+成交回报）。别只看压测工具报告，必须去被测端日志数业务条数。
§
工作规范（2026-11-17 定案）：每次任务完成后必须①写对应的工作日志（work_log/YYYYMMDD.md 追加本次会话记录）；②若总结出经验教训类内容，必须融合进对应的知识库条目（而非只留在日志里）——知识库需按主题归并、可检索，避免同类教训重复踩坑。
§
任务收尾三件套（用户强制规范）：1) 结论写入 svn_work/<编号>_<主题>_<日期>.md；2) 工作日志写入 work_log/<YYYYMMDD>.md；3) 可复用的经验教训写入 MEMORY.md（mnemon_runtime_memory target=memory）或对应知识库文档，不得遗漏。
§
清理禁区补充（用户 2026-12-05 明确）：`~/.config/Code`（VS Code 配置/扩展数据，约 2.4G）与 `~/.chat`（约 4.9G）**必须保留，不得清理**——即使磁盘紧张也不动这两项。已确认二者完好未被删除。
§
42 服务器（x86 Intel Xeon Gold 6242R，80 核）API 压测完整隔核配方（出自 svn_work/02-API侧性能优化/142，2026-12-06 实测复核）：① `systemctl stop irqbalance`（它会静默覆盖 IRQ 亲和）；② SFC 中断合并必须**拆开**设 `ethtool -C ens41f1np1 adaptive-rx off` + `rx-usecs 0` + `tx-usecs 0`（带 adaptive-tx 因 sfc 不支持会**整条命令失败且不报错**）；③ 环形缓冲 `ethtool -G ens41f1np1 rx 2048 tx 2048`；④ ens41f1np1 的 32 个 IRQ 全部绑 cpu4；⑤ 客户端 `taskset -c 4-7`（NUMA0，网卡 numa_node=0，绑 node1 会 +1.67 µs）；⑥ mock 交易所不能与客户端抢核（原在 10/13/16/18，应挪到 40-47 并分散）；⑦ `tcp_low_latency=1` + `qdisc pfifo_fast`（fq_codel 有排队延迟）。另：42 网卡是 Solarflare sfc，Onload 已装但**对 API SendMessage 无收益**（142：3613 vs 3688；本轮：5700 vs 7938），因 49 侧已开 instanta 旁路，两端加速栈不兼容。
§
42 服务器 API 压测（2026-12-06 实测，代价 2 µs 的坑）：**`taskset -c 4-7` 会被配置文件里的 `cpu_id` 覆盖**。`perf_1000tps_fte_config.json` 带 `cpu_id:31`，而 42 的 NUMA 布局是 node0=0-19,40-59（网卡 ens41f1np1 numa=0）、**node1=20-39,60-79**，CPU31 在 node1 ⇒ 工作线程被拉去跨 NUMA，P50 从 3.85 µs 劣化到 5.7 µs（+1.9）。**历史基准（123/142/202）用的都是 `test_config_sz_capture.json`，其 `cpu_id=-1`（不绑），必须用这个配置**。判据：若 SampleMessage 呈 1.7µs/5.7µs 双峰，先查配置 `cpu_id` 落在哪个 NUMA node，不要怀疑内核网络栈。
§
run_* 启动脚本的**分支推断陷阱**（2026-12-07 实测，差点发布错误结论）：`run_trunk|run_svn|run_sit/dse_stack/start_dse_stack.sh` 用**脚本自身路径**匹配 `*/gt_trunk/*`、`*/gt_svn/*`、`*/gt_sit/*` 推断 FTE_BRANCH，但 `run_sit`/`run_svn` 的路径里**不含 `gt_sit`/`gt_svn`** ⇒ 静默回落到 `trunk`，`RUN_DIR=run_trunk`，**实际启动的是 trunk 的 ute/dse/数据/配置**。规避：启动前必须 `export FTE_BRANCH=<分支> WORK_ROOT=/home/lsz/work_repo`；判据：启动后立刻 `readlink /proc/$(pgrep -f 'ut[e] -n UTE_84'|head -1)/exe` 与 `/proc/$(pgrep -x dse|head -1)/exe` 必须指向目标分支的 run_*，否则数据作废。
§
GT FTE 定长字段填充不一致的**通用排查法**（2026-12-07 在 gt_sit 实测命中）：症状是 `DoLogOn` 报 `No fund_data for fund_id XXX branch_id YYY`，但日志里明明有该账户的 `fund_info_manager Init ... fund_index N` 插入记录。根因是**同一字段两侧填充字节不同**：登录报文经 `CopyToArray` 用**空格 0x20** 补齐，而 `.bin` 定长记录原样读取是 **NUL 0x00** 填充，`std::map<tuple<...>>` 按字节 memcmp ⇒ 查找必失败。**确诊法**：在 `GetData` 临时打印查询 key 与同 fa 的库内 key 的 hex（`31 30 ... 20 20` vs `31 30 ... 00 00`）。**修法**：加 `NormalizeFixedKeyField`（截断到首个 NUL 后补空格），在**插入侧与查找侧都归一化**。gt_trunk 有该修复、gt_sit 原本没有（trunk 8 处 / sit 0 处）。
§
替换 git 仓库工作区时**必须保留仓库自有元文件**（2026-12-07 实测踩坑）：把 49 的源码树整体覆盖进 `/home/lsz/code/work/gt_sit` 时，因 49 侧没有 `.gitignore`，`rm -rf` + rsync 把仓库的 `.gitignore` 也删了，导致原本被忽略的大文件（`json_api_tester` 122/123/119MB、`connect.sdf` 116MB）被 `git add -A` 纳入暂存——GitHub 单文件上限 100MB，推送必被拒。**正确做法**：替换前先 `git checkout HEAD -- .gitignore .gitattributes`（或用 rsync 的 `--exclude` 排除这些元文件，删前先备份），再 `git reset && git add -A`，最后用 `git diff --cached --name-only | while read f; do stat -c %s "$f"; done` 复检有无 >80MB 文件。判据：暂存区出现 >100MB 文件 = 忽略规则失效。
