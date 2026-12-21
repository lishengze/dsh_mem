---
id: "8cbd4270-80e6-423c-994d-273d598ae951"
title: "Ubuntu 24.04 fcitx4+搜狗拼音与 IBus 冲突排查：GTK4/IBus 误判纠正与“只留搜狗”清理（2026-12-21）"
description: "Ubuntu 24.04 GNOME(Xorg) 上 fcitx4+搜狗与 IBus(libpinyin) 冲突的排查结论（zenity 属 GTK4 走 IBus 的误判纠正、GTK4 无 fcitx4 模块）、已执行的“只留搜狗”清理（gsettings 输入源、mask IBus 服务、禁用 fcitx googlepinyin）、验证结果、备份与回退步骤。"
status: "active"
created_at: "2026-12-21T04:24:55.133Z"
updated_at: "2026-12-21T04:24:55.133Z"
content_hash: "4451d0a1699b8ad2b4ff997482f4454add3f0f7b5cc93cbaac4468dc0c00790d"
source_paths:
  []
session_ids:
  - "078bdbdb-fa69-4029-b026-2941e1492b4b"
memory_body_ids:
  []
---

# Ubuntu 24.04 GNOME(Xorg) 下 fcitx4 + 搜狗拼音与 IBus 冲突排查及“只留搜狗”清理（2026-12-21）

目标：让搜狗拼音成为唯一中文输入，排查“中文输入不出字 / 被截走”的真实原因，并记录已执行变更与回退方法。未卸载任何软件包。

## 1. 关键结论与纠错

- 之前用 `zenity` 打出“你好”被误判为搜狗正常：**`zenity` 是 GTK4 程序**（`ldd` 链接 `libgtk-4.so.1`），Ubuntu 24.04 的 GTK4 immodules 只有 `im-ibus.so`，没有 fcitx4 模块。那个“你好”实际来自 **IBus 的 `libpinyin` 引擎**（`im-config`/IBus 引擎为 `libpinyin`，GNOME 输入源含 `('ibus','libpinyin')`），不是搜狗。
- 停掉 `ibus-daemon` 后 `zenity` 只能输出 `nihao`（原始键盘输入），说明它不经 fcitx；而 **GTK3 测试窗口**（python3 + Gtk3）在 fcitx 下按 Ctrl+Space 能打出“你好”（`fcitx-remote` 状态 1→2，`IMName=sogoupinyin`），说明 fcitx4 + 搜狗引擎本身正常。
- 因此 **GTK4 应用（设置、Nautilus、文本编辑器、zenity 等）在 fcitx4 下无中文输入是框架限制**（fcitx4 无 GTK4 immodule），不是搜狗安装损坏；要支持需 fcitx5 方案或保留 IBus。
- 另有干扰项：fcitx 的 `googlepinyin` 引擎在 `~/.config/fcitx/profile` 的 `EnabledIMList` 中排第一（`fcitx-diagnose` 警告“第一个默认输入法是 googlepinyin”），卸载它并不能解决搜狗被截走的问题。
- XIM 层：`XIM_SERVERS = @server=ibus, @server=fcitx`（ibus 在前），走 XIM 的应用会优先连 IBus；IBus 后台进程为 `ibus-daemon --panel disable --xim`。

## 2. 已执行变更（“只留搜狗”，未卸载包）

| 项目 | 变更 |
| --- | --- |
| GNOME 输入源 | `org.gnome.desktop.input-sources sources` 与 `mru-sources` 均改为 `[('xkb','cn')]`（删除 `('ibus','libpinyin')`） |
| IBus 自启 | `systemctl --user mask org.freedesktop.IBus.session.GNOME.service` 与 `org.freedesktop.IBus.session.generic.service`（在 `~/.config/systemd/user/` 建到 `/dev/null` 的链接）；`ibus-daemon` 已停止 |
| fcitx 引擎 | `~/.config/fcitx/profile`：`googlepinyin:True→False`；`EnabledIMList=googlepinyin:False,fcitx-keyboard-cn:True,sogoupinyin:True`；`IMName=sogoupinyin` |
| 启动 | fcitx 以 `/usr/bin/fcitx -d` 运行；搜狗 `sogoupinyin-watchdog` / `sogoupinyin-service`（`/opt/sogoupinyin/files/bin/`）自动拉起；`~/.config/autostart/fcitx-daemon.desktop` 负责登录自启 |

变更前后对照：`XIM_SERVERS` 由 `@server=ibus, @server=fcitx` 变为 `@server=fcitx, @server=ibus`。

## 3. 验证结果

- `fcitx-diagnose`：启用的输入法只剩 `fcitx-keyboard-cn` 与 `sogoupinyin`；默认输入法为键盘 `fcitx-keyboard-cn`（提示已正确设置）。
- GTK3 测试窗口：`fcitx-remote` 状态 1 → Ctrl+Space → 2，输入 `nihao` → 结果 `你好`。
- 360 安全浏览器（Chromium 内核）：候选窗口已能弹出（XIM/IM 已连到 fcitx，不再被 IBus 截走）。
- IBus 验证：无 `ibus-daemon` 进程，IBus 服务为 `masked`。

## 4. 代价与遗留

- GTK4 应用失去中文输入（设置、文本编辑器、Nautilus、zenity 等），除非保留 IBus 或改用 fcitx5。
- `ibus-libpinyin`、`fcitx-googlepinyin` 两个包仍在，仅停用/禁用；如需彻底清除可 `sudo apt remove ibus-libpinyin fcitx-googlepinyin`，不做不影响搜狗。
- 若日后要恢复 GTK4 中文输入，可解除 IBus 屏蔽并重新加入 GNOME 输入源（与搜狗并存，两套并存会再次出现 XIM 抢占）。

## 5. 备份与回退

备份目录：`/home/lsz/.backup/sogou-20261221/`，含 `fcitx-profile.bak`、`fcitx-config.bak`、`fcitx-profile-before-edit.bak`、`input-sources.txt`、`input-mru-sources.txt`、`ibus-service-state.txt`。

```bash
# 1. 恢复 fcitx 配置
cp ~/.backup/sogou-20261221/fcitx-profile.bak ~/.config/fcitx/profile
# 2. 恢复 GNOME 输入源
gsettings set org.gnome.desktop.input-sources sources "[('xkb','cn'),('ibus','libpinyin')]"
gsettings set org.gnome.desktop.input-sources mru-sources "[('ibus','libpinyin'),('xkb','cn')]"
# 3. 解除 IBus 服务屏蔽
systemctl --user unmask org.freedesktop.IBus.session.GNOME.service org.freedesktop.IBus.session.generic.service
systemctl --user start org.freedesktop.IBus.session.GNOME.service
# 4. 重启 fcitx
fcitx-remote -e; /usr/bin/fcitx -d
```

## 6. 复现用的验证手法（可复用）

- 用 `fcitx-remote` 读状态（0 关闭 / 1 未激活 / 2 激活），配合 `XTest`/Xlib 发送 Ctrl+Space 与键入，从应用取回结果文本。
- 区分 GTK 版本：`ldd $(which zenity)`；GTK3 则用 PyGObject `Gtk.Window` 建测试窗。
- 排查“是不是 fcitx 在接输入”：`xprop -root XIM_SERVERS`、`dbus-send` 查 `org.fcitx.Fcitx` 的 PID 所有者、`fcitx-diagnose` 看默认 IM 与启用引擎。
- 搜索输入法模块：`/usr/lib/x86_64-linux-gnu/gtk-4.0/*/immodules`（只有 ibus）对比 GTK3 的 `im-fcitx.so` 缓存。
