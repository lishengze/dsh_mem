工作规范（用户 2026-11-05 强化）：所有产出（代码文件、SQL 脚本、测试代码、文档等）均须多轮复查——每轮审查该轮涉及内容并查漏补缺，直到某轮结束时零修改；只要某轮发现并修改了一处内容，就再开一轮全面审查。复查≠验证：验证答「能不能跑」，复查答「对不对、全不全」。
§
提交规范（用户 2026-11-05）：把本目录(gt_trunk)提交到远程 git 时，兄弟目录 gt_svn、gt_sit 的内容也要一并提交并同步到远程。三者是同一远程 server_5 的不同分支：gt_trunk=trunk、gt_svn=svn_remote、gt_sit=svn_sit；每次提交后三者都应为 0 0（与上游同步）。
§
同步规范（用户 2026-11-05）：与远程仓库同步时，也要三个目录按顺序从远程 git 拉取——gt_trunk(trunk) → gt_svn(svn_remote) → gt_sit(svn_sit)，逐个 fetch+rebase（或 ff-only）并核对 0 0。与「提交三仓」规则配对，构成双向同步纪律。
§
grc_trunk 强化规则（用户 2026-11-05 要求，权威条款在 task/task_rule.md 第 3 章）：所有产出（代码/SQL/测试代码/文档）须多轮全量复查，直到某轮零修改；判据为六项（逻辑正确性、边界与异常、命名一致性、格式与结构、引用与路径、架构一致性）；每轮按分类核查清单过一遍；工作日志必须写"复查记录"（轮次|对象|发现|改动|是否零修改），无记录视为未复查；连续 3 轮仍有修改则停止细节打磨、回阶段 2 规划重审方案。
§
DSE/DomainServer 工作环境铁律（用户 2026-11-06）：所有组件（dse、domain_server、FTE 等）的编译、部署、运行、测试都必须在 docker 容器 otc 内进行；domain_server 是 AMI 预编译二进制，不需要编译，只需从 work_lib/AMI/bin 部署到统一运行目录。
§
环境铁律：dse、domain_server 等所有组件的编译、部署、运行、测试一律在 docker 容器（otc）内进行；domain_server 是 AMI 预编译二进制，不需要编译。
§
跨仓同步规则（用户 2026-11-08，权威条款在 task/task_rule.md 第 14 章）：任一仓库对「源代码之外的部分」（上场数据、测试客户端 mock_client、模拟交易所、运维脚本、配置、文档规则、构建适配）升级后，必须考察另外两仓是否需要同步升级，并在工作日志写明「同步/不同步及依据」；禁止默认不同步。三仓测试部署已改为分支独立目录 ${WORK_ROOT}/run_<trunk|svn|sit>。
§
SVN 代码提交铁律（用户 2026-11-09 明确要求）：**SVN 源码提交只能由用户手动执行**。Agent 可做只读操作（svn status / diff / info / log / update 前的检查、写提交命令到 task_svn.txt），但**绝不自动执行 `svn commit`（及 svn add/revert/delete 等写操作）**。需要在提交前把要提交的文件清单、分组、提交信息、覆盖核对与注意事项整理妥当，交用户手动提交。
§
清理 /home/lsz/code 磁盘空间的规则（用户 2026-11-10）：只允许清理「编译中间产物」（.o/.make/.gch/.pch/.ipch）和「过期测试日志」两类，其他文件一律不得删除。流程：先统计 >10M 文件出统一文档 → 用户确认 → 再删。重要教训：memory_database/data 下的 *redolog*.log 是内存数据库重做日志（数据库数据，不是运行日志），online_data/、test/data/ 属上场数据，均严禁删除；.svn-base/.pack 是 VCS 元数据严禁删除；docker 容器 otc 内编译产生的文件属主为 root，普通用户无删除权限，需 sudo 手动清理。
§
trade_trunk 仓库纪律（用户 2026-11-11 决定）：① 超过 80 MB 的第三方安装包/依赖与运行期数据（KGBP_TOOLS/AMO安装包.zip 4 GB、报盘全量包、**/AMI/AMI.tar.gz、KGBP/tools/zookeeper/dataDir、Boost 预编译库等）一律写入 .gitignore 不入库，文件保留在磁盘；② 体系文件（task/ memory/ study/ work_log/ Prompt.md）只走 git，不整理 SVN 提交清单（本机未装 svn 命令）；③ origin 已定为 server_11（空仓库），本地 dev 为工作分支，2026-11-11 已推送并与 origin/dev 同步 0 0；④ 旧的 server_10 是 ADK/AAF 知识库的无关历史（1373 文件、12 个同名文件冲突），已不用。
§
rm_kmdb.sh（内存库清理，4 份副本：x64 业务/全局、arm 业务/全局）2026-11-11 起默认直接强制清理、不再交互确认；-c 才人工确认（无终端拒绝 exit 1），-n 预览、-p 保护模式、-y/-f 兼容别名。SVN 只跟踪 arm 两份，x64 两份随 git。
§
DSE 联调关键事实（2026-11-12 实测，gt_trunk/trunk）：① dse "exit=157/170" 根因是 fte/dse/CMakeLists.txt 的 GLOB_RECURSE 把残留 dse/build/ 下 CMake 自检 CompilerIdCXX.cpp 的假 main 链进 exe，顶掉 libaaf.so 的框架 main（自检：nm -D dse | grep -w main 应为 U）；已改为 EXCLUDE REGEX "/build(_cmake)?/"。② dse 必须设 ATP_CFG=<dse.xml 目录>（放 cwd 无效）；ute 必须设 RUN_DIR/UTE_LIB_PATH 指分支目录（run_trunk，env.sh 默认是 ${WORK_ROOT}/run）+ ATP_CFG=$RUN_DIR/etf_test_sh/cfg + ATP_DATA=$RUN_DIR/etf_test_sh。③ 委托被 FTE 拒绝 "order req length 106 too short" 的根因：API gw_head.h 的 TradeOrderReq 缺 policy_id，FTE TradeOrderReqLayout=108 而 API 组包 106；补 uint16 policy_id 后体长 108。已补法后 GW 用例 5/5 PASS。④ dse_deps 需用 ATP 现构建的 libabf_util/biz_msg/tech/msg_proto（旧库缺 26 个 Pkt* vtable），干净重链后 ldd -r 未定义符号=0。
§
DYS-FRAMEWORK 的 fte/fte/include/share_communication/share_comm_external_message.h 在 SVN 里是 CRLF，而 git（.gitattributes eol=lf）把它变 LF → 直接 svn commit 会成整文件重写（+383/-377）。提交前必须先归一：perl -i -pe 's/\r?\n/\r\n/' <file>（幂等，实测 diff 收敛到 +71/-9、CR=439）。
§
共享内存委托布局最终结论（2026-11-13，policy_id 叠加远程方案Q）：share_common::TradeOrderReq=124B，ulStrategyKey@0、trade_order_user@8、trade_order_info@78、reserved[8]，业务体 116B；policy_id 业务体内偏移 106（本对象 114，差 8=key 前缀）。svn_work/108 中「policy_id@106、ulStrategyKey@108」的旧结论已被方案Q（key 前置）取代。
§
本机（lsz 开发机）git 访问 GitHub 走代理的**全局**方案（2026-11-26 落地）：直连 22/443 均不通，只有 HTTP 代理 172.16.0.11:3128 可达，且该代理**只放行 CONNECT 443、拒绝 22**；HTTPS 路线无可用凭据（credential.helper=manager-core 但未安装）。故写入 `~/.ssh/config`（0600，此前无此文件）：`Host github.com` → HostName ssh.github.com / Port 443 / User git / ProxyCommand `corkscrew 172.16.0.11 3128 %h %p` / StrictHostKeyChecking accept-new / ConnectTimeout 15（另有一条同样的 `Host ssh.github.com` 块）。这样所有仓库的 `git@github.com:xxx` URL 无需仓库级配置即可 fetch/push（/home/lsz/code 下 14 个 GitHub 仓库实测可达）。先前在 otc_src 写入的仓库级 core.sshCommand 与 url.insteadOf 已撤销，避免双份配置。临时绕开代理：`ssh -F /dev/null -T git@github.com`。另注：环境变量 HTTP_PROXY 写成 127.16.0.11:3128（笔误，应为 172.16.0.11，不在 ~/.bashrc 等 profile 中，由会话注入），HTTPS_PROXY 正确。
§
git-lfs 的代理坑（2026-11-26 在 gt_trunk 实测）：git-lfs **不读** `~/.ssh/config`，它自己发 HTTPS 到 lfs.githubusercontent 的 `https://lfs.github.com/<owner>/<repo>/locks/verify`（push 时必调，因 lfs.locksverify 默认 true），因此必须配 HTTP 代理。`~/.gitconfig` 全局 `http.proxy` 会被 git-lfs 继承（实测：清空所有 *_PROXY 环境变量后仍连通）。真正的元凶是环境变量 `HTTP_PROXY=http://127.16.0.11:3128`（把 172 误打成 127，`127.16.0.11` 是回环段 → connection refused）；`HTTPS_PROXY` 是对的。已执行 `git config --global http.proxy http://172.16.0.11:3128`（原 ~/.gitconfig 备份为 .gitconfig.bak.20261126），此后环境变量对错都不影响 git/lfs。备选兜底：`git config --global lfs.locksverify false`（本机全部仓库 lfs 跟踪文件数=0，关闭无副作用）；或 `git lfs install --skip` 不装 lfs filter。代理环境变量不在 ~/.bashrc/.profile 中，是 IDE/桌面会话注入的。
§
gt_trunk 体系门禁（2026-11-27 落地，仅主仓；gt_svn/gt_sit 无 study/ 不同步 KB）：pre-commit 四道 = check_doc_placement / check_doc_guide / auto_review_gate / check_doc_refs（仅提示）；cron */20 1-6 跑 auto_review_daemon.sh --once 写 pending。一键 `bash task/review/install_gates_linux.sh --with-cron`，逃生 `SKIP_GATES=1 git commit` 或 `--no-verify`。工作日志标题必须用 `## 任务：`，否则 review_prepare.sh 抓取静默为 0（11-25 全丢、11-26 丢 3/4 实例）。
§
四台测试机免密登录（2026-11-28 落地）：本机公钥 `~/.ssh/id_ed25519.pub`（备注 lsz-dev-20261128）已加入 **49(10.189.111.49)/121(10.189.65.121)/122(10.189.65.122)/42(10.189.111.42)** 的 root，统一 `ssh -p 2201 root@<ip>` 免密；authorized_keys 必须 600、.ssh 700、属主 root（StrictModes 过宽会静默拒绝）。42 原本 22 只对同网段开放、2201 缺 firewalld 端口，已 `--permanent --add-port=2201/tcp` 打通；本机到 42 仍只能用 2201。教训：`firewall-cmd --reload` 会用 permanent 覆盖 runtime，42 上 38140/38141/39143/39144 四个 runtime-only 端口曾被清掉（已补），reload 前先 diff permanent 与 runtime。
§
用户要求：所有测试改动、上场数据修改前必须先做备份，再进入下一步；验证结论不被"看似通过"的压测结果替代（如规则未真正加载时拒单为 0 只是假象）。
