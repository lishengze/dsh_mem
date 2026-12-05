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
工作规范（2026-11-17 用户明确要求，跨会话长期遵守）：每次任务完成都必须写工作日志（追加到 work_log/YYYYMMDD.md，只追加不覆盖，日期以系统 date 为准）；若本次总结了经验教训类内容，必须融合进对应知识库（otc_src 走 study/knowledge_base_system/ + study/knowledge_base/ + memory/*.md + Prompt.md；gt_trunk 走 study/knowledge_base_system/ + svn_work/ + Prompt.md + MEMORY.md 索引），不能只写在对话或临时文档里。
§
otc_src 推送口径：本地 master 的 upstream 是 origin/dev（branch.master.merge=refs/heads/dev），origin/master 是一条无共同祖先的废弃线（停在 S:2026_5_3）。向主线提交必须用 `git push origin HEAD:dev`，直接 `git push`/推 master 会被 non-fast-forward 拒绝或推错目标；禁止 force。推完核 `git rev-list --left-right --count HEAD...origin/dev` = 0 0。
§
task_svn.txt 写法（用户 2026-12-04 明确要求，长期遵守）：task_svn.txt **只放待执行的 SVN 提交命令**；新的提交命令一律**追加到文件末尾**，不要整篇重写、也不要混入说明性文字。每次提交的背景/方案/改动点/验证证据/边界/遗留等**详细说明另写独立文档**，不得塞进 task_svn.txt。当前落点：otc_src/task/svn_conflict/task_svn.txt（SVN 客户端在 docker 容器 otc 内，容器路径 /mnt/work/otc_src）。
§
GT/FTE 复测环境铁律（2026-12-05 实测，49(FTE+DSE+DS) + 42(客户端+仿真交易所)）：① **ute 必须以 lsz 用户启动**，root 启动会因 `ute_dse_producer.lock` / `UTE_84_842_21.lck` Permission denied 而 `UteMessageManager init failed` 静默退出（无日志无端口）；② **`dse_stack/start_dse_stack.sh <sz|sh>` 是市场互斥的**，启动一个市场会停掉另一市场的 dse，切市场必须整链重建、不能只重启 ute；③ **端口在听 ≠ 服务可用**（ute 33002 持续 LISTEN 但日志出现 `IO service thread has been stoped` 后不再处理请求，需靠日志尾部判定）；④ **`run_test.sh` 失败时保留旧报告**，判读前必须 `rm -f` 旧报告并核 mtime（两次运行各用例耗时完全一致即为读到旧报告的破绽）；⑤ 案例补字段（如 `policy_id`）**只能加在 `request`，绝不能加到 `expected_response`**，否则全部误报"字段未在回报中找到"；⑥ `run_shm_test.sh --market sh|sz --mode func|perf|all [--tps N]` 是 SHM 通道入口；**一个 ute 只接受一个登录会话**——API 通道（mock_client）跑完后直接跑 SHM 会 `error_code=3` 登录失败，必须**重启 ute 后立刻跑 SHM**（SHM 排队延时实测 P50 1.45µs/P99 1.9µs；出队到发送 P50 29.6µs 但均值 570µs 长尾严重，疑 TimeTest 同步写日志自耗）；⑦ webui 控制台在 server 形态下只驱动 FTE 节点，`func`/`capture` 会被 gate 拦（需在客户端节点 42 执行），`build`/`deploy` 可用。
§
SHM 性能分析口径铁律（2026-12-05 实测）：`analyze_perf.py` 必须带 `--from-line <本次运行起始行>`，否则会把当天历史批次的样本一并统计，「批次之间的空闲时间」被算进延迟、凭空造出毫秒级长尾（实测误判：场景②均值 570~910µs/P90 0.8~4.4ms；加窗口后 P50 31.8µs、均值 32µs、P99 37µs、Max 83µs，无长尾）。**判据：报告"识别样本数"必须等于本次发送笔数**（如 5000 对 5000），否则窗口错。另：49 上部署的 analyze_perf.py 旧版不支持 `--from-line`，需从仓库 `DYS-FRAMEWORK/fte/test_all/strategy_test/analyze_perf.py` 同步。
