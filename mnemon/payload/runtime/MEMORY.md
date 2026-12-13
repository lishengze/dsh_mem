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
gt_trunk 编译优化关键发现（2026-12-12）：把 CMake 编译选项对齐到 b2（补 -g/-Wall/-Wno-inline/-finline-functions/-ftemplate-depth-128/-std=c++11 后），**DYS clean 全量从 1285.39 s 涨到 1559.69 s（+274.3 s，+21.3%）**，其中 **-g 是主因**（每个 TU 生成完整调试信息，agw 577 个 TU、biz_impl 43 个库）。-O3/-pthread/-fPIC 两侧本来就有、不产生增量。处理方向：在 Release 选项块加 -DRELEASE_DEBUG_SYMBOL 开关（默认 ON 保持与 b2 一致），本地追速度时才关。-j32 vs -j8 对比用户已取消，不做。
§
gt_trunk 编译优化终态约定（2026-12-12 用户两条硬约束）：① **CMake 编译/链接参数必须与 b2 完全一致**，否则优化无意义；② 优化只针对**全量编译**（生产打包不做增量），增量重编耗时不能当收益。b2 的 Jamroot 写死 `<debug-symbols>on`，故 b2 Release 自带 `-g`，**不能用"去 -g 换速度"当优化手段**（RELEASE_DEBUG_SYMBOL 开关已取消）。全量 Release 权威基线（排除 api/fte，-j32）：FW 1939 cpp/1689.00 s（install 18.55 s）+ DYS 1259 cpp/1551.39 s = 3198 cpp/3240.39 s。已完全一致的组件：msg_parser / gw_framework/gw / gw_external_msg/V1 / tech / gw_impl/dxs；loginserver 的 entry_wrapper+gtjautil64 不能去掉（Encode 未定义，b2 疑似经 libtest.so 间接带入）。
§
测试 ARM 编译机 91 实测（2026-12-12，插桩全量统计）：**同并发下 ARM 单文件成本是 x86 的 1.84 倍**（-j32：ARM 42.0 s/文件、81754 s 总耗时、墙钟 3072 s；x86/134 22.9 s/文件、44398 s、1687 s）；**ARM 上堆并发反噬**——-j128 单文件涨到 163 s（×3.9，内存带宽/LLC 打满），128 核只比 32 并发快 1.6%（3122 vs 3072 s），外推最优点在 -j48~64（约 2200~2400 s，仍慢于 x86）。教训：单文件对比会被长尾样本误导（messages_atp_te_part_1 在 ARM 109 s vs x86 113 s），必须用串行总耗时/单文件均值/并发曲线判据。结论：主力编译继续用 134（x86/32 核），91 作多平台验证机。
§
42 服务器性能测试环境（2026-12-13 四次环境对比后定论）：① 拓扑 node0=0-19,40-59（网卡 ens41f1np1 在此）、node1=20-39,60-79，L3=36MB 单 socket，默认无 isolcpus。② 8 个 mock_exch_server 手工 nohup/setsid 启动（无 systemd、无自启，重启即停服；启动命令存 `/tmp/restore_mockexch.sh`）。③ **环境侧优化已穷尽，四种环境对比**：基线 4212ns / isolcpus v1(managed_irq,domain,10-13) 4489ns / 纯 isolcpus 10-17 时 4342.6ns / 回滚后 4345.6ns —— **isolcpus 无效甚至有害，`managed_irq,domain` 单是多加两词就差 146ns**。④ **两个假设被否证**：L3 污染（停光 mock_exch 反而更慢）、isolcpus 提速。⑤ 关键性质：`② 提交总耗时`=SendMessage 全程=4.3µs，**是异步发送**（49 侧 ping 往返 47µs 远大于它），所以是纯客户端开销，不含网络；再压缩只能改 `process_etf_order` 业务代码。⑥ **历史报告里从无 3.6~3.8µs 数据**（全是 1e18 量级未初始化内存值），该数字另有出处。⑦ 环境坑：42 是 UEFI+BLS 引导，`/etc/default/grub` 改了不生效，必须改 `grub2-editenv` 的 `kernelopts`；备份在 `/root/isolcpus*_backup_*`（含 ROLLBACK.sh）。
