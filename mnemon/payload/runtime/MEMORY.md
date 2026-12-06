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
磁盘清理规则（2026-11-10 定，2026-12-05 三轮实操后更新）：可清理项＝「编译中间产物（.o/.make/.gch/.pch/.ipch）」「过期测试日志」「缓存（pip/npm/pnpm/vscode-cpptools/回收站）」「陈旧构建树（如 gt_trunk/build/build_cmake|build_ninja，gitignore 内、git 未跟踪）」。**redolog 例外（2026-12-05 用户授权可删）**：`memory_database/data/*redolog*.log` 原定"严禁删"，用户已授权清理；删除前必须三查（`fuser` 无占用、无内存库进程、`git ls-files` 未跟踪），且删前确认配置里有 `<redolog size=... number=.../>`（`conf/kgbp.xml` 为 256M×3）——该环由配置在启动时自动重建；`.jdb` 库数据文件**仍严禁删**。硬禁区不变：`.svn-base`/`.pack`、`online_data/`、`test/data`、`.jdb`、`gt_test` 上场资产。**踩坑**：按 mtime 批量删 .log 误删 21 个 git 跟踪日志（otc_src 15/grc_trunk 5/gt_svn 1），用 `git ls-files -d -z | xargs -0 git checkout --` 恢复；删前必须预览 `git ls-files -d`。参考量级：/home 238G，三轮共回收 66G（226G→160G）。
§
工具教训（2026-12-05 实测两次踩坑）：`pkill -f <pattern>` **会匹配当前命令行自身**——若同一条命令里出现目标字面串（哪怕只是后面要 `rm -rf` 的路径），pkill 会把执行它的 shell 一起杀掉（表现为工具返回 `[killed by signal: SIGTERM/SIGKILL]`）。正确做法：① 模式用字符类规避自身匹配，如 `pkill -f 'marsc[o]de'`；② **同一条命令里不得出现目标的字面路径**，杀进程与删目录必须分成两条命令执行。另：删除 VS Code 扩展的数据目录前，须先用 `code --uninstall-extension <id>` 正规卸载，否则运行中的扩展会把目录重建。
§
清理禁区补充（用户 2026-12-05 明确）：`~/.config/Code`（VS Code 配置/扩展数据，约 2.4G）与 `~/.chat`（约 4.9G）**必须保留，不得清理**——即使磁盘紧张也不动这两项。已确认二者完好未被删除。
§
部署铁律（2026-12-06 49 实测教训）：主程序与 dlopen 插件 .so 必须同版本部署——部署的 run_trunk/libutedatainit.so 是 11-20 旧版（sizeof(FTE_ETFParamsInfo)=488），主程序 12-06 新版（512），导致访问新增成员越界、多线程 SIGSEGV(si_addr=0x1011)。判据用 readelf --debug-dump=info 比对 DW_AT_byte_size，不能只看文件时间；日志停在 16KB 整数倍且末行截断=异常退出丢尾部缓冲。
§
上场数据填充陷阱（2026-12-06 49 实测）：account_share_ute_<分区>.bin 末行被追加工具用 NUL 填充（正常行是空格填充），而 LoadFundInfo 走 CopyToArray 空格补齐、LoadAccountShare 裸赋值，导致 account_share_manager 报 Cannot find key in share_map。定位法：按 BinHeader(53B)+context_row_bytes 解析 .bin，比对两侧前 26 字节 key 集合差集；修复：备份后仅把字符字段区(偏移0..72)的 0x00 归一为空格，数值字段不动，同源副本全部要改。详见 KB16 案例二。
§
性能测试方法论（2026-12-06 FTE 实测教训）：**内置探针口径（如 FTE_LATENCY 构建的 T0~T10 / ER_PROBE）的改善百分比，不能外推为 wire 时延改善**。实例：把 OrderManager 的 std::map 换 unordered_map 后，探针 encchk 从 1.19→0.55 µs（−54%），但抓包口径 ER 段只从 1.18→1.04 µs（−12%），下行 4.04→3.92~4.01。原因：探针构建（-DFTE_LATENCY）改变代码布局、内联决策与缓存行为。正确做法：探针只用于**看相对构成**，最终必须用最终口径（instanta_tcpdump 硬件时间戳抓包）复核。另：探针开关是 `FTE_LATENCY`（sample_timepoints.h 外层 #ifdef），不是 `FTE_NETCARD_TEST`；thread_local 探针会跨单复用，需按合理性阈值过滤。
