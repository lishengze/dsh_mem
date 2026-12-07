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
本机 GNOME 46.2 X11 桌面壁纸变黑（2026-12-07 排查）根因链：mutter 未持有 `_NET_WM_CM_S0` 选择 → GDK `screen.is_composited()`=false → DING(Desktop Icons NG) 放弃 ARGB 视觉、建 depth-24 不透明桌面窗 → 壁纸被黑窗盖住。诊断三招：`xwininfo -id <Desktop Icons 窗口>` 看 Depth（24=坏、32=好）、ctypes 调 `XGetSelectionOwner(_NET_WM_CM_S0)`（0=无人接管）、`journalctl --user -b | grep "Unable to set Transparency"`。临时修法：ctypes 脚本 `XSetSelectionOwner` 抢占 `_NET_WM_CM_S<n>` 并常驻，再 `gnome-extensions disable/enable ding@rastersoft.com`，窗口变 depth 32、壁纸恢复（脚本在 ~/.local/bin/dsh-claim-cm-selection.py，不持久）。彻底修法：注销/重新登录让 mutter 重新注册合成管理器。附带发现：`~/.config/monitors.xml` 有 22 组历史布局、含已断开的显示器，导致 X 虚屏 8528x5760、显示器被排在 y=2880、HDMI-1-0 幽灵输出；且 mutter 开着实验特性 `x11-randr-fractional-scaling`。
§
C/C++ 编译报"成员不存在"但头文件里明明有的**第一排查点：编译器用的是哪份头文件**（2026-12-07 在 gt_sit 实测）：`api/gw_api_boost/CMakeLists.txt` 的 include 分支写反了——Linux 走 `$ATP_RES_ROOT/gw_framework/gw_fw/include/gw/external/codec`（**2025-06-20 的预装旧副本**，`AgwMsgCustLoginReq` 无 `mac`/`ip`），Windows 才用源码树；而源文件用**裸文件名** `#include "messages_agw_external.h"`，按 `-I` 顺序取到了旧副本 ⇒ 报 "has no member named mac/ip"。**确诊法**：`grep -oE "\-I[^ ]+" <target>/CMakeFiles/*.dir/flags.make` 逐个 `[ -f "$dir/x.h" ]` 验证。**修法**：`include_directories(BEFORE ${CMAKE_CURRENT_SOURCE_DIR}/../../gw_external_msg/V2/external/include/gw/external/codec)`。注意路径层级：CMAKE_CURRENT_SOURCE_DIR 是 `DYS-FRAMEWORK/api/gw_api_boost`，`../../` 才到 `DYS-FRAMEWORK`。修复后该文件错误 18→7，剩余全是 `boost::chrono` vs `std::chrono` 的 `expires_from_now` 类型不匹配。经验：**预装目录（work_atp/cmake/...）的头文件可能是旧版本，构建应以源码树为准**。
