环境铁律：dse、domain_server 等所有组件的编译、部署、运行、测试一律在 docker 容器（otc）内进行；domain_server 是 AMI 预编译二进制，不需要编译。
§
SVN 代码提交铁律（用户 2026-11-09 明确要求）：**SVN 源码提交只能由用户手动执行**。Agent 可做只读操作（svn status / diff / info / log / update 前的检查、写提交命令到 task_svn.txt），但**绝不自动执行 `svn commit`（及 svn add/revert/delete 等写操作）**。需要在提交前把要提交的文件清单、分组、提交信息、覆盖核对与注意事项整理妥当，交用户手动提交。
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
体系文件 git 仓库（/home/lsz/code/work/gt_trunk，存 svn_work/ work_log/ task/ memory/ study/）当前状态：远程 `origin` = server_5，工作分支 **trunk**，2026-12-08 已推送并与 origin/trunk 同步。① 超过 80 MB 的第三方安装包/运行期数据（AMI.tar.gz、报盘全量包、Boost 预编译库、zookeeper dataDir 等）一律 .gitignore 不入库；② 体系文件只走 git，不整理 SVN 提交清单；③ 提交前有 pre-commit 门禁三关：①文档归类 ②**新增编号文档必须登记到 `svn_work/00_文档导引_按序号总览.md` 对应类目表**（否则拦截）③复盘门禁（>7 天未做日报阻塞，且 `task/review/.state/pending_review.md` 存在即阻塞，做完写 `task/review/weekly_YYYY-MM-DD_report.md` 后跑 `bash task/review/auto_review_daemon.sh --clear` 清除）。
§
work_store 每日日志中枢（2026-12-09 落地并推送）：cron 两条 — 12:00「午间档」/ 18:00「晚间档」→ `task/daily_sync/daily_sync.sh --slot noon|evening`。扫描 gt_trunk/otc_src/trade_trunk/api_trunk/grc_trunk/jzjy_trunk/ami_trunk（本机 ami_trunk 实际目录是 ami）的 `work_log/YYYYMMDD.md`，抽取任务/结论/经验教训写入 `work_task/YYYY/MM/YYYYMMDD.md` 的「AI 总结」节；只改该节、先备份到 .state/backup/、按 evidence_sha+note_sha+slot 指纹幂等；复盘只备数据（调各仓 review_prepare.sh），报告仍由 agent 执行。cron 环境无模型 API Key（GUI 走账号令牌），故汇总为确定性抽取，模型精炼用 SYNC_LLM_CMD 钩子可选。规范见 task/task_rule.md 第14章、work_task/README.md、task/daily_sync/README.md。
§
KGBP 指令类业务测试铁律（2026-12-10 trade_trunk 实测）：① `SetLbmSucc("处理成功")` 只表示处理器没抛异常，**不等于业务成功**——真实业务码在 910003 回执的 `result` 字段，`result=0`(kNormal) 才是成功，`result=1` 是 kInsFormatWrong（指令格式异常）。② 910001 报文必须给全 11 个公共头字段（source/send_time/instruction_id/outside_ins_id/outside_info/comments/op_org_id/oper_id/oper_way/station_addr/trust_code），缺则 `RTControlInstruction::Unpack` 报"入参[source]未找到"。③ `instruction_id` 每轮必须不同，重复会被框架去重返回 15018。④ VerifyFields 必填校验是**短路返回**，只报第一个缺失字段，补字段要一次对照完整清单。⑤ 测试前必须 `rm -rf /tmp/kgbp_run/memory_database/*` + 清 SysV IPC，否则上轮数据导致 5106「客户信息已经存在」。⑥ 无 SONAME 的同名 .so 不能同时存在于 bin/ 和 function/（ld.so 当两个库加载，全局单例初始化两次必崩）。⑦ 给类加 `visibility("default")` 会改变 vtable 弱符号合并，跨 DSO 构造对象 SIGSEGV，要导出只导出具体成员。⑧ 容器内 KGBP publication 走 lo、mock_client 订阅绑物理网卡时组播不通，校验改用服务端回执日志。
§
/home/lsz/code/work 属主统一（2026-12-10）：全树 81.7 万条目已全部改为 lsz:lsz（原 24.7 万 root 条目，分布在 ami/docker_software/grc_trunk/otc_src/QFII_UTE/run_trunk/trade_trunk/work_atp 及 api_trunk/trunk/.svn、gt_trunk/DYS、gt_test/run、gt_svn/build_root 等嵌套目录）。批量 chown 前必查四件事：是否挂载点、setuid/setgid、ACL、符号链接数；本机 work 树有 10317 个符号链接（59 个绝对路径，含指向 /usr/lib64 的系统库），必须用 chown -h 否则会改到系统库。改完必须用 find . ! -user lsz 全树复核，不能只看顶层 ls。容器 otc 挂 /home/lsz/code → /mnt，容器内 uid 1000=kgms 与宿主 lsz 同号，属主变更后容器视角自动变 kgms，读写不变。
