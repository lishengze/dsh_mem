---
id: "43eee027-31f5-4449-a503-a387c62d13a2"
title: "ARM 上 OceanBase ODBC 三件套与 OTC 全局节点实测部署口径（168 SIT）"
description: "168 SIT 实测：ARM(aarch64) 上 OceanBase ODBC 三件套实际为解包到 /u01、unixODBC 由 OTC_Global/unixodbc 顶替、驱动依赖跨两目录解析；全局节点当前仅启用 tradedb 内存库 XA（ODBC 非必需）；含 odbcinst/odbc.ini 形态、分层验证、仓库模板与现场取值差异教训。"
status: "active"
created_at: "2026-12-04T09:26:10.695Z"
updated_at: "2026-12-04T09:26:10.695Z"
content_hash: "bfe2f2f3ede759a8dcc9a8236d83544b29a06b1e3707f7fbd8716cdee19001c5"
source_paths:
  - "study/knowledge_base_system/16_ARM离线ODBC与全局节点部署.md"
  - "study/knowledge_base_system/12_远程环境访问.md"
  - "otcsrc/tools/ASF/app_start.sh"
  - "kgbp_arm_global/conf/kgbp.xml"
session_ids:
  - "2afd1d79-567f-48aa-a838-3064f8b8d553"
memory_body_ids:
  []
---

# ARM 上 OceanBase ODBC 三件套与 OTC 全局节点实测部署口径

对象：Kylin V10 aarch64（内核 4.19.90-89.34.v2401.ky10.aarch64）的 OTC 全局节点主机（SIT 168 `gateway-cust`，10.187.225.168）。结论全部来自该机现场实测（`/proc/<kgbp>/environ`、`ldd`、`odbcinst.ini`/`odbc.ini`），已同步落库为 `study/knowledge_base_system/16_ARM离线ODBC与全局节点部署.md`（433 行）与 `12_远程环境访问.md`；提交 `6c72ea27`。

## 1. 关键结论：ODBC 三件套不一定是前置依赖

168 上的全局节点当前只启用一个 XA：

```xml
<xa name="tradedb" load="libjstp_database_mgr_xa.so" entry="JSTP_XA_DBMGR" xaopen="2mdbglobal" />
```

即**只连内存库**。`otcdb1/otcdb3/otcdb4/tradingconfigdb` 等 OB 物理库 XA 全部未启用（未注释的 otcdb XA 计数 = 0），kgbp 主程序本身也未链 ODBC。

推论（用于排期决策）：**只让全局节点跑起来时，三个 ODBC 包不是必须的**；它们是"将来启用 OB 物理库 XA 做数据同步（80300300）"的准备。最小可运行路径 = 部署 `OTC_Global` + 内存库，先跳过 ODBC。

## 2. 实际安装形态：解包铺开，而非 rpm

| 项 | 实测 |
|---|---|
| `/u01/obclient/lib/` | `libobclnt.so.20`（注意是 **libobclnt**，不是 libobclient.so） |
| `/u01/ob-connector-odbc/lib64/mariadb/` | `libobodbc.so`（目录内唯一文件） |
| `/u01/unix-odbc/` | **不存在**，`isql` 也没有 |
| `rpm -qa` 查三包 | **空** → 不是 `rpm -ivh`，而是解包到 `/u01` |
| unixODBC 实际来源 | **`/home/archforce/OTC_Global/unixodbc/`**（部署目录自带，扁平结构含 `libodbc.so.2`） |

因此"必须装上 `ob-unixodbc`"是错误前置：驱动管理器由部署目录顶替。`OTC_Global/unixodbc/` 里还放了一份 `libobclnt.so.20`，与 `/u01/obclient/lib/` 那份 **md5 完全相同**（`cb9f3ab3…`），互为备份。

组件链：`libobclnt`（C 库）← `libobodbc.so`（驱动）← `libodbc.so.2`（驱动管理器）← kgbp。缺哪一段报什么错，见 doc 16 的对照表。

## 3. 依赖解析：两个依赖来自不同目录

未加 `LD_LIBRARY_PATH` 时 `ldd libobodbc.so` 出现 `libobclnt.so.20 => not found`、`libodbcinst.so.2 => not found`；带上运行进程的真实路径后全部解析：

```
libobclnt.so.20  => /u01/obclient/lib/libobclnt.so.20
libodbcinst.so.2 => /home/archforce/OTC_Global/unixodbc/libodbcinst.so.2
```

这正是"没装 ob-unixodbc 也能跑"的机制。排查驱动问题时**必须用运行进程的 `LD_LIBRARY_PATH` 复现**，裸 `ldd` 的 not found 是假象。

运行进程真实环境（取自 `/proc/980894/environ`，比读启动脚本可靠）：

```
ODBCSYSINI=/etc
ODBCINI=/etc/odbc.ini
ODBC_LOG_DIR=/home/archforce
LD_LIBRARY_PATH=/u01/unix-odbc/lib:/u01/obclient/lib:/u01/ob-connector-odbc/lib64/mariadb:../xa:../function:../module:../sqllib/gauss:/home/archforce/OTC_Global/bin/../unixodbc:.
```

`/u01/unix-odbc/lib` 虽不存在但仍在变量里 —— 无害，是模板统一下发的（仓库 `otcsrc/tools/ASF/app_start.sh:895/901/917` 即为该模板来源，同时确定了三路径顺序与四个环境变量取值）。

取法：`cat /proc/$(pgrep -x kgbp)/environ | tr '\0' '\n' | grep -i odbc`。

## 4. 现场配置形态

`/etc/odbcinst.ini`：段名 `Oceanbase`（小写 b），**无 `Setup` 行**：

```ini
[Oceanbase]
Description = ODBC for Oceanbase
Driver = /u01/ob-connector-odbc/lib64/mariadb/libobodbc.so
```

`/etc/odbc.ini`：3 个 OTC 数据源，均指向 OBProxy `10.187.160.118:2883`（**2883，不是 2881**），`OPTION=4`、`charset=UTF8`，凭据不入库：

| DSN | Database |
|---|---|
| `otc_comm_sit` | tradingdb |
| `otc_cfg_sit` | tradingconfigdb |
| `otc_market_sit` | tradingdb |

另有一条与本议题无关的 `tradedb = MySQL ODBC 8.0 ANSI Driver`。

**两处密码形态不同（最易错）**：`odbc.ini` 里是明文（驱动直连用），`kgbp.xml` 的 `xaopen` 里是密文（`encrypt(用户名,明文)` 生成），二者不能互换。

## 5. 仓库模板 ≠ 现场取值（本次最大教训）

| 项 | 仓库模板（`kgbp_arm_global/conf/kgbp.xml`） | 168 实测 |
|---|---|---|
| 安装方式 | 建议 `rpm -ivh` | 解包到 `/u01` |
| `ob-unixodbc` | 建议安装 | 未装，部署目录顶替 |
| DSN 名 | `frac_comm_dev` / `otc_market_dev` / `frac_cfg_dev`（XA `xaopen` 首段即 DSN） | `otc_comm_sit` / `otc_cfg_sit` / `otc_market_sit` |
| 客户端库名 | `libobclient.so` | `libobclnt.so.20` |
| 是否用 ODBC | 隐含必需 | 当前未使用 |

可复用规则：**DSN 名、主机、端口、账号这类环境相关值必须现场取；仓库模板只能当"结构参考"，不能当结论**。`kgbp.xml` 的 `xaopen` 首段确实就是 DSN 名（映射关系仍有效），但映射到的具体 DSN 由环境决定。

## 6. 分层验证顺序（跳步会白排查）

1. 带真实 `LD_LIBRARY_PATH` 跑 `ldd libobodbc.so`，无 `not found`；
2. `isql -v <DSN>` 连通（本机无 isql 时该步只能借其他节点/临时装 unixODBC）；
3. 进程起来且 `kgbp.xml` 启用了对应 `otcdb*` XA；
4. 业务码 80300101 数据上载 / 80300300 数据同步落地。

## 7. 仍需现场核对（当时未实测）

ODBC 驱动实际文件名与绝对路径（`odbcinst.ini` 必须写绝对路径）、`/etc/odbcinst.ini` 驱动名、`/etc/odbc.ini` 实际 DSN 参数、运行进程真实环境变量、全局节点 `kgbp.xml` 的 `system id`/`local_ip`/`as_num`、三个包版本与来源、`$HOME/log` 是否存在。全局节点侧 `local_ip` 必须等于本机交易网卡 IP（168 上为 10.187.225.168），否则 Hare 报 `hare inferface ... does not in device`、`hare_init ret=70301`。

## 8. 相关仓库文档

- `study/knowledge_base_system/16_ARM离线ODBC与全局节点部署.md` —— 完整安装/配置/验证流程与 7 项现场核对清单
- `study/knowledge_base_system/12_远程环境访问.md` —— 远程链路（本次已更正为 `开发1(10.189.111.49:2201) → 10.189.111.28 → 10.187.160.55 → 目标`，旧 `.27/lishengze` 链已失效）
- `otcsrc/tools/ASF/app_start.sh`（895/901/917 行）—— 生产级 ODBC 环境变量模板
- `kgbp_arm_global/conf/kgbp.xml` —— XA 配置结构参考
