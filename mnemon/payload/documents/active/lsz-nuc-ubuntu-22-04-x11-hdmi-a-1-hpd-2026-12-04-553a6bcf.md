---
id: "553a6bcf-deea-4346-8fbf-c8a07df1d2f3"
title: "lsz-nuc Ubuntu 22.04 桌面两处显示故障排查：X11 无合成器致壁纸黑屏 + HDMI-A-1 唤醒 HPD 中断风暴（2026-12-04）"
description: "同一台台式机（Intel i915 TGL，三屏：HDMI-1 AOC Q2490W1 + DP-2 竖屏 + DP-3）的两条独立证据链：GNOME X11 下 mutter 未注册为合成器/stage view 分配失败导致壁纸不渲染；以及锁屏唤醒后 1 号屏（HDMI-1）需断电才恢复的 HPD 中断风暴。含已做变更、待验证状态与分层修复方案。"
status: "active"
created_at: "2026-12-04T05:24:06.981Z"
updated_at: "2026-12-04T05:24:06.981Z"
content_hash: "ce86e8b0282d77101da3ec850b984c6eb0c0579e9b5e4007bd0aab390527e846"
source_paths:
  []
session_ids:
  - "c305ccbb-d575-4e6c-8490-57f99e5a49ed"
memory_body_ids:
  []
---

# lsz-nuc 桌面显示故障排查（2026-12-04）

同一台主机、同一次会话内先后处理两个**互相独立**的显示问题。记录证据链、已执行变更、未验证状态与修复优先级，便于复现与后续定位。

## 环境事实（实测）

- 系统：Ubuntu 22.04 + GNOME，**X11 会话**；内核 `6.8.0-149-generic`（另装 `6.8.0-138-generic`）。
- 显卡：Intel `0000:00:02.0`，i915，`display version: 12`（TGL），DMC `tgl_dmc_ver2_12.bin`，DRI 驱动 `iris`；Xorg 侧 GLX/DRI3/AIGLX 均正常初始化。
- 显卡输出口：`DP-1`、`DP-4` **空闲**；`HDMI-1` + `DP-2` + `DP-3` 已占用。
- 实际 xrandr 布局：
  - `HDMI-1` 2560x1440+0+0 primary（AOC **Q2490W1**，EDID 厂商 2017 年第 44 周，序列 AP90744Z01700）
  - `DP-3` 2560x1440+0+1440
  - `DP-2` 1600x2560+2560+320 **left（竖屏旋转）**
- 企业侧存在水印程序 `dvc-watermark.sh` → `dvc-watermark-exe`（`/opt/APPS/LVUAAgentInstBaseRoot/bin/`），会创建覆盖全屏的顶层窗口。

## 问题 A：桌面/壁纸不渲染（黑屏，图标也可疑）

### 证据链

1. `_NET_WM_CM_S0: not found.` — **没有合成器管理器注册**；GTK `is_composited()` 返回 `False`。
2. `ding@rastersoft.com` 日志三次报 `DING: Unable to set Transperancy under X11!`（每屏一次）；实测其桌面窗口为 **Depth 24**，透明窗口需 Depth 32 ⇒ 无法透出壁纸，只能画成纯黑。
3. mutter 自报 `as a X11 window and compositing manager`，但同日志出现 `Can't update stage views actor ... needs an allocation` — **stage view / GL 渲染管线失效**，所以壁纸本身也画不出来。
4. 矛盾点：mutter 同时启用了两个实验特性 `scale-monitor-framebuffer`、`x11-randr-fractional-scaling`，而所有显示器均为 1x 缩放 ⇒ **X11 分数缩放实验特性是 stage view 分配失败的高度可疑诱因**。
5. 排除项：壁纸文件存在、GDK-Pixbuf 解码正常、gsettings 值正确；`xwd` 抓 root window 全黑（1750 字节）属正常现象（无合成器时内容由 gnome-shell 直接渲染，root 本身为空），不能用它当"壁纸没画"的独立证据 —— 判据应改用 `import` 抓屏采样桌面空白区像素。

### 已执行变更

| 项 | 操作 | 备注 |
| --- | --- | --- |
| `org.gnome.mutter experimental-features` | **清空** | 原值备份在 `/tmp/mutter_features.bak`；全 1x 缩放下移除无副作用 |
| ding 扩展 | 临时禁用 | 先解除遮挡以隔离变量 |
| 壁纸 | 排查中曾临时切换（`warty-final-ubuntu.png` = Ubuntu 22.04 默认紫水母；另试 `jj_light_by_Hiking93.jpg`），**已恢复**为用户原设置 `ubuntu_by_arman1992.jpg` | |

### 未完成 / 待验证

- 清空实验特性后**未重启 gnome-shell**，改动尚未生效，问题是否解决**未经验证**。
- 明确**拒绝**使用 `gnome-shell --replace`：会话内使用会被 gnome-session 判定 shell 退出，有连带关闭用户全部窗口（VS Code / 微信 / 浏览器）的风险。已请用户手工执行 `Alt+F2 → r → Enter`（仅重启 shell，不关应用）。
- 本机**无** `xdotool`/`xte`/`wmctrl`，python `Xlib` 亦不可用 ⇒ 无法远程模拟 `Alt+F2 → r`，只能由用户在本地完成。
- 若重启后仍黑屏，后续排查顺序：① `dvc-watermark-exe` 是否 hook X11 合成；② `monitors.xml` 与实际布局不符（记录的是 DP-2+DP-3 双横屏堆叠，实际是 HDMI-1 横屏 + DP-3 横屏 + DP-2 竖屏，壁纸可能画到错误区域）；③ 切 Wayland 会话（合成器内建，从根上规避）。

## 问题 B：锁屏唤醒后 1 号屏（HDMI-1）不亮，需给显示器断电重开

### 证据链

```
13:10:38 kernel: i2c i2c-2: sendbytes: NAK bailout.
13:10:40 kernel: i915 0000:00:02.0: [drm] HPD interrupt storm detected on connector HDMI-A-1:
                  switching from hotplug detection to polling
```

- 本次开机累计 **9 次** I2C/EDID 失败；HPD 风暴在启动历史中仅出现 1 次（即本次）。
- 机理：锁屏 → GNOME 让显示器进 DPMS 休眠 → 该 2017 年 AOC 在休眠/唤醒时 HDMI 第 19 针 HPD 电平抖动 → DDC/I2C 通信失败（NAK）→ 内核判为中断风暴并把该口**从中断检测降级为轮询** → 唤醒时连接状态检测不及时/失败 → 黑屏；显示器断电重开强制重新握手（HPD 拉高 + 重读 EDID）才恢复。
- 驱动层已无可用开关：内核 6.8 的 `modinfo i915` 中**已移除** `enable_hpd_polling`，`enable_hpd` 也不存在 ⇒ 老办法 `i915.enable_hpd_polling=1` 在该内核上无效。
- 相关设置：`org.gnome.desktop.session idle-delay = 0`、`sleep-inactive-ac-type = 'nothing'`、screensaver 锁屏开启；DPMS 的 Standby/Suspend/Off 均为 0 且已启用。

### 修复优先级

1. **首选根治**：把该屏从 HDMI 改接 DP（`DP-1`/`DP-4` 空闲）。DP 有标准链路训练，唤醒可靠性高于 HDMI 依赖 HPD 电平。
2. 换一根短的优质 HDMI 2.0 线并确保两端插紧（HPD 风暴最常见诱因是线材/接触）。
3. 显示器 OSD：关闭 Auto Source / HDMI 深度睡眠/节能，信号源固定为 HDMI。
4. 软件缓解（不根治）：`/etc/default/grub` 的 `GRUB_CMDLINE_LINUX_DEFAULT` 加 `i915.enable_dc=0` → `sudo update-grub` → 重启，减少休眠深度。

### 免插拔的临时恢复

```bash
DISPLAY=:0 xrandr --output HDMI-1 --off
sleep 2
DISPLAY=:0 xrandr --output HDMI-1 --mode 2560x1440 --pos 0x0 --primary
```

若报 `cannot find mode` 或无反应 ⇒ DDC 已完全失联，只能给显示器断电，反向印证需换线/换口。

## 可复用方法论

- **判定"壁纸没渲染"要用抓屏像素采样**（`import` + `convert ... txt:`），不要用 `xwd` 抓 root 窗口（无合成器时必然全黑，是假信号）。
- 先分清**软件渲染层**（合成器是否注册 `_NET_WM_CM_S0`、stage view 是否正常）与**链路层**（HPD/DDC 是否通）—— 后者断掉时任何 X/GTK 层手段都救不回来。
- 涉及会话级操作时，`Alt+F2 → r` 与 `gnome-shell --replace` 的风险等级差异极大，不要用后者代替前者。
- 同时观察 `journalctl -k` 中的 `i915`/`drm`/`HPD`/`i2c` 与用户态 gnome-shell 日志，两类线索分别指向不同根因。
