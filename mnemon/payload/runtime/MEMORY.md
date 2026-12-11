环境铁律：dse、domain_server 等所有组件的编译、部署、运行、测试一律在 docker 容器（otc）内进行；domain_server 是 AMI 预编译二进制，不需要编译。
§
SVN 代码提交铁律（用户 2026-11-09 明确要求）：**SVN 源码提交只能由用户手动执行**。Agent 可做只读操作（svn status / diff / info / log / update 前的检查、写提交命令到 task_svn.txt），但**绝不自动执行 `svn commit`（及 svn add/revert/delete 等写操作）**。需要在提交前把要提交的文件清单、分组、提交信息、覆盖核对与注意事项整理妥当，交用户手动提交。
§
体系文件 git 仓库（/home/lsz/code/work/gt_trunk，存 svn_work/ work_log/ task/ memory/ study/）当前状态：远程 `origin` = server_5，工作分支 **trunk**，2026-12-08 已推送并与 origin/trunk 同步。① 超过 80 MB 的第三方安装包/运行期数据（AMI.tar.gz、报盘全量包、Boost 预编译库、zookeeper dataDir 等）一律 .gitignore 不入库；② 体系文件只走 git，不整理 SVN 提交清单；③ 提交前有 pre-commit 门禁三关：①文档归类 ②**新增编号文档必须登记到 `svn_work/00_文档导引_按序号总览.md` 对应类目表**（否则拦截）③复盘门禁（>7 天未做日报阻塞，且 `task/review/.state/pending_review.md` 存在即阻塞，做完写 `task/review/weekly_YYYY-MM-DD_report.md` 后跑 `bash task/review/auto_review_daemon.sh --clear` 清除）。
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
远程环境接入（2026-12-10 实测，15 台全通，配置存 work_store/work_sum/remote_data/remote_env.json v2.0 + 服务器连接配置总览.md，复测脚本 _probe_all.py）：① OTC SIT 176/177/168/169 直连 2201，archforce 只认口令 HyzxCjyh@305（密钥被拒）；② 178/179 只有 22 端口，须经 176:2201 跳板；③ OTC UAT 20/26（archforce）、38/39（root，archforce 亦可）口令 Otcxtxc@2026，全部经 168:2201 跳板后走目标 22；④ GT 开发机 49/42/121/122 用 2201 + root 密钥免密（lsz 未授权）；⑤ GT 编译机 134 只能经 49「先登录再 ssh」（49 禁 TCP 转发，ProxyJump/direct-tcpip 均被拒），lsz 免密。铁律：本机到内网 22 端口普遍被策略拦截，任何新机器先测 2201；一条 SSH 连接只能握手一次，认证失败重试必须重建隧道否则报 banner 错误。
§
跨机源码同步铁律（2026-12-11 编译优化任务踩坑）：本机→49→134 的 rsync **必须带 --delete**（并排除 build*/cmake_build/.svn）。不带 --delete 时 SVN 已删除或从未入库的文件会永久留在 134，制造"更新代码后仍然同样报错"的假象。另：rsync -a 保留 mtime，会把 134 上已重新生成的产物覆盖回旧版，因此**生成物（messages_*.h/types_*.h）mtime 不能作为新旧判据**。任何"源码级"编译报错，第一步先 `svn info <file>` 确认该文件在当前分支受控（例：trunk 报错的 agw_msg_ext_direct_repay_multi_appoint_processor_v2.cpp 实际只在 01Branches/QFII_UTE 分支存在，是 134 上的残留）。
§
gt_trunk 编译耗时优化（134 编译机）关键操作事实：① 134 登录必须 本机→ssh -p 2201 root@10.189.111.49→ssh lsz@10.189.109.134（49 禁 TCP 转发、无 nc，不能 ProxyJump）；② 编译环境 env134.sh（WORK_ROOT=/home/lsz/code 等 7 个变量）；③ b2 二进制不在 PATH，位于 $BOOST_ROOT/b2；④ 跑 cmp_python_2.sh 必须同时给两套变量：b2 侧 ATP_RES_ROOT=$WORK_ATP_ROOT/b2 + MP_RES_ROOT=$WORK_ATP_ROOT/b2/msg_proto，cmake 侧 CMAKE_ATP_RES_ROOT=$WORK_ATP_ROOT/cmake + CMAKE_MP_RES_ROOT=…/cmake/msg_proto，否则 b2 -n 报 path-constant MP_RES_ROOT 空、对比结果假性全红；⑤ 134 时钟比本机慢约 6-8 分钟，跨机比时间戳要留意；⑥ 6 个工程会从 XML 生成消息代码（atp_te.xml 三个消费者 + dxs_tcp_msg.xml / agw_external.xml / ors.xml+ors_new_bse.xml），改了 XML 后要 touch 强制重新生成。
§
gt_trunk 编译耗时优化任务的**唯一正确基准**（用户 2026-12-11 明确）：对象是 DYS + DYS-FRAMEWORK **除 api/fte 之外的全部组件**，且必须 **Release 模式**（`-DCMAKE_BUILD_TYPE=Release` + `-DBUILD_API_FTE=OFF`，`-j32`）。Release 实测基线：FW 1939 cpp / 1678.41 s / install 31.92 s；DYS 1259 cpp / 1298.52 s；合计 3198 cpp / 2976.93 s（49.6 min），两仓均 0 error。Debug 数字（FW 1383 s、DYS 1590 s）只证明"能编过"，**不可当基线**；且用户已取消 -j8 vs -j32 对比，优化只围绕 Release 下的并发/依赖图/耗时文件改造。134 上构建目录在 /home/lsz/code/{DYS,DYS-FRAMEWORK}/build_rel。
§
134 编译机磁盘教训（2026-12-11）：根分区 525G 曾被写满（剩 20K），导致 Release 编译报 `致命错误：写入 /tmp/xxx.s 时出错：设备上没有空间` 并连锁失败。根因是 `-O3 -g` 下超大翻译单元（biz_framework/query/src/engine_business_processor_query.cpp 约 1.2 万行）的中间 .s 巨大，且同机并存 4 个构建目录约 88G。处置：保留日志到 /home/lsz/code/logs_debug/ → 删 Debug 构建目录（build_j32、build_134）→ `export TMPDIR=/home/lsz/code/tmp` → **从零重跑，不续跑**（写满时留下的 .o 可能被截断，续跑会静默复用坏目标文件）。铁律：编译机预留 ≥1.5 倍构建目录空间；不要长期并存 Debug/Release/历史构建目录。
