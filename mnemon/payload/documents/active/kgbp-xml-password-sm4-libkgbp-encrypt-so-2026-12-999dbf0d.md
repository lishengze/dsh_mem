---
id: "999dbf0d-1887-47fb-804b-1310f19c4eb1"
title: "kgbp.xml password 字段加密机制实证（SM4 + libkgbp_encrypt.so，2026-12-05）"
description: "kgbp.xml 中 password（如 kocadb/kmdb_server 模块）密文的来历实证：配置注释规定的 encrypt(用户名,明文) 自描述形态、底层为国密 SM4（libkcbpcrypt.so 导出 SM4_*）、由 libkgbp_encrypt.so 在进程启动期完成替换、无独立加密命令行工具、密钥派生未逆出及四条失败分支、配套已知明文/密文对照与实操注意事项。"
status: "active"
created_at: "2026-12-05T05:37:38.430Z"
updated_at: "2026-12-05T05:37:38.430Z"
content_hash: "8840ae4c8ce53603a577fc9d6b2e224e884db0f1a2871db33a5bfe06fbd2c98e"
source_paths:
  - "otcsrc/kgbp_arm/conf/kgbp.xml"
  - "otcsrc/kgbp_x64_linux/bin/libkgbp_encrypt.so"
  - "doc/kgbp/kgbp_hare.md"
  - "study/knowledge_base_system/07_环境与排障.md"
  - "work_log/20261205.md"
  - "task/online_task/主备测试方案/主备测试方案.md"
  - "work_log/20261026.md"
session_ids:
  - "201c7a6b-da04-4b4c-b271-9e79aecccbd7"
memory_body_ids:
  []
---

# kgbp.xml `password` 字段加密机制实证（2026-12-05）

**起因**：`otcsrc/kgbp_arm/conf/kgbp.xml` 的 `module name="kocadb"` 里
`user="root@jzjy_mysql#haiguangOb"`、`password="+1W5iNE5..."`（Base64），
被问到该 password 如何确定、生成与依据。

结论先行：**它是 `encrypt(用户名, 明文密码)` 的结果——国密 SM4 加密后 Base64 编码**；
加密由 kgbp 进程自身在启动期完成（`libkgbp_encrypt.so`），仓库里**没有**独立的加密命令行工具；
密钥派生细节未逆出，但**不影响使用**（写自描述形态让进程自己算）。

## 1. 依据一：配置注释就是规范

`kgbp.xml` 内三处注释明写规则（`kocadb` 同步段、服务注册段、外部连接校验段）：

```xml
<!--user:同步到物理数据库用户名;password:同步到物理数据库密码（密文）。
    加密方式：使用 encrypt(用户名,明文密码) 进行明文密码加密-->
```

即密码字段是**密文**，且写法上支持"自描述"形态，由进程识别 `encrypt(...)` 后替换。
`hare.conf` 亦有对应说明：`# 支持明文配置形成加密串，示例如：encrypt(PASSWORD)`。

## 2. 依据二：算法是 SM4，不是 AES

`nm -D` / `strings` 取证：

```
libkcbpcrypt.so：
  SM4_EncECB / SM4_DecECB / SM4_EncCBC / SM4_DecCBC    (源文件 sm4.cpp)
```

旁证：目标密文 Base64 解码后**恰为 16 字节**，等于一个 SM4 分组长度。
（`doc/kgbp/kgbp_hare.md` 中 `encrypt` 一词另有一层含义指 Hare 存储加密开关 off/sm4，
与该 password 字段不是同一机制，勿混淆。）

## 3. 依据三：谁在加密——kgbp 自己，无独立工具

| 项 | 结论 | 取证方式 |
|---|---|---|
| 加密库 | `libkgbp_encrypt.so`（各产包 bin 下均有 ARM/x64/win 版本） | 全仓文件名扫描 |
| 导出接口 | `EncryptString(user,plain,out,len)`、`EncryptPassword`、`EncryptConfPassword`、`DecryptUserPassword` | `nm -D` |
| 启动期入口 | `StartEncryptModulePassword()`、`StartEncryptModuleXaOpenString`、`StartEncryptModuleDiskdbString`、`EncryptHareZkPassword` | `nm -D` |
| 调用者 | `kgbp` 与 `kgbpas` 均链接该库 | `readelf -d` |
| 独立可执行工具 | **不存在**（bin 下只有 clear_tool/hare_stat_tool 等无关程序） | 目录扫描 |

库内错误串进一步印证语义与"密钥绑定用户名"：
`Encrypt {} Error. The format should be 'encrypt(username,password)'`、
`Decrypt Password Failed, userName Is Null.`、`DecryptPassword:{} Failed, username:{}`。

## 4. 依据四：一组已知明文/密文对照

仓库内三处独立记载同一对应关系（测试库口令，`root` 为用户名）：
`study/knowledge_base_system/07_环境与排障.md:679`、`task/online_task/主备测试方案/主备测试方案.md:159`、
`work_log/20261026.md:236/253`。可用于校验任何"我用某个算法算出来的"假设是否与现场一致。

## 5. 实操口径（推荐做法）

在 `kgbp.xml` 直接写自描述形态，让进程启动时替换：

```xml
<kmdb_server addr="0.0.0.0:7603" user="root@jzjy_mysql#haiguangOb"
             password="encrypt(root@jzjy_mysql#haiguangOb,明文密码)" />
```

三点注意：
1. `encrypt()` 内用户名必须与 `user` 属性**完全一致**（解密需要用户名，密钥与用户绑定）；
2. 改前备份 conf —— 168 现场落盘的是已加密 Base64，`encrypt(` 只出现在注释里，
   说明进程会把明文表达式**回写/替换**为密文；
3. 改 `kgbp.xml` 必须**重启节点**才生效（KB 已记的易错点）。

同时注意同一口令在两处形态不同：`kgbp.xml` 是 SM4 密文，
`/etc/odbc.ini` 的 `Password` 是**明文**（驱动直连用），不可互相照抄。

## 6. 未确定项与失败分支（如实保留，避免重复踩）

| 尝试 | 结果 |
|---|---|
| key = MD5(user)、SM4-ECB，PKCS7 与零填充 | 与已知密文不匹配 |
| key = user 零填充到 16 字节 | 不匹配 |
| key = MD5(user@dsn#...) 全串 | 不匹配 |
| ctypes 调 `EncryptString` | `rc` 恒 1、输出恒空 —— 疑需 `StartEncryptModulePassword` 先建立密钥上下文 |
| 反汇编 `EncryptString` | 内部先 `find(arg2)` 再 `rfind(',')`，印证入参是**整段 `encrypt(...)` 表达式**而非分开的 user/plain；返回类型为 int（按指针声明会段错误） |

仍未逆出密钥派生。**最快验证路径**：在可重启的测试节点写入
`password="encrypt(root,123456)"`，启动 kgbp，看文件被替换成的值是否等于 KB 记载的密文——
相等即证明整条链自洽，无需知道密钥。

## 7. 相关记录

- `study/knowledge_base_system/07_环境与排障.md` §35.5 之后「3. 密码字段的加密机制（2026-12-05 实测补充）」
- `work_log/20261205.md` —— 完整排查路径（含上述四条失败分支）
- 提交：`285904c5 docs(kb): 补充 kgbp.xml password 字段的加密机制（SM4 + libkgbp_encrypt）`（rebase 到 `3f0c494c` 后推送，未 force）
- 相关托管文档：`43eee027-31f5-4449-a503-a387c62d13a2`（168 SIT ODBC 部署口径）已记"两处密码形态不同"，
  本文补齐其**机制层**（算法、库、谁生成、如何写）
