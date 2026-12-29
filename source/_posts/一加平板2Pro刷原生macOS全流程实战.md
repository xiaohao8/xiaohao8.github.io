---
title: 一加平板 2 Pro（ColorOS 17）刷原生 macOS 全流程实战
date: "2026-12-30 02:05:00"
updated: "2026-12-30 02:05:00"
tags:
  - macOS
  - 一加平板
  - 刷机
  - Bootloader
categories:
  - 技术
excerpt: 记录一次一加平板 2 Pro（OPD2413，12 GB + 256 GB，ColorOS 17.0.1.200）刷入原生 macOS 27.3.1 的全过程：ColorOS 17 下用工程 ABL 解锁、官方全量包本地安装把 B 槽切回 A 槽、installer.img 串口协议 I 加数字令牌、宿主机 HTTP 中继加速、无人值守自动装机，以及 /run/installer-hold 导致 boot_slot.py 失败的真实排障。
comments: true
---

> 适用机型：一加平板 2 Pro（OPD2413）/ OPPO Pad 4 Pro（OPD2409），骁龙 8 至尊版（SM8750）
> 实测环境：OPD2413 · 12 GB + 256 GB · ColorOS 17.0.1.200（F.38）· Windows 11 电脑 · 全新安装单系统 macOS 27.3.1（26C91）
> 实测日期：2026-12-29　全程约 1.5 小时（其中下载 + 写盘约 40 分钟）

## 写在前面

这台一加平板 2 Pro 出厂就是 ColorOS 17。社区里常说“ColorOS 17 封了 BL 解锁”，但实测仍可用第三方“秒解锁”工具走通：靠 Shark 临时 root 把**工程 ABL** 写进 `abl_a/abl_b`，再在工程 fastboot 下执行 `fastboot flashing unlock`。随后遇到第二个坑：ColorOS 17 的「本地安装」全量包**不自动切槽、还会把原厂 ABL 写回**，需要再取一次临时 root 重写工程 ABL 并手动 `switch_slot`。

最终结果：macOS 27.3.1 成功启动，单系统 `macos` 布局（macos 分区约 204 GiB，`userdata` 留 16 GiB 占位），全程从解锁到首次开机约 1.5 小时。

> ⚠️ **风险告知**：解锁 BL 会清空全部数据并通常失去原厂保修；刷机有变砖风险。本文仅记录实测过程，照做后果自负；所有破坏性操作前请先备份。部分步骤涉及读写底层分区，请确认理解每条命令后再执行。

## 一、准备清单

### 硬件

- 一加平板 2 Pro（OPD2413），电量 ≥ 60%（最好 100% 并插充电器）
- 支持数据传输的 USB-C 数据线
- Windows 10/11 电脑（macOS / Linux 同理，命令换成对应版本）

### 文件与工具

| 用途 | 名称 | 来源/备注 |
| --- | --- | --- |
| 解锁 | 一加 Pad 2 Pro·秒解锁 BL v2.0.0 | 酷安帖（见文末链接）；内置 `abl_ubl.img`、`KernelSU.apk`、`base.apk`（Shark） |
| 官方安装器 | `installer.img`（v1.0.1，100,663,296 字节） | yzddmr6/onepluspad-2pro-macos Releases；SHA-256 `03c5cf4582ede520682f8ba51f135dd3af06bcf04d93bc46b5170aef1fe27802` |
| 官方全量包 | ColorOS 17.0.1.200（F.38），8,791,822,864 字节 | 用 OTA 接口查同版本全量包 |
| 平台工具 | `adb.exe` / `fastboot.exe`（platform-tools） | Google 官方；Windows 需装好 OPPO/一加 USB 驱动 |
| OTA 查询 | `oplus_ota_v3.py`（移植自 OTA-Pulse） | 查询当前版本的全量包地址 |
| 自动化脚本 | `serial_cmd.ps1` / `drive_installer.py` / `pc_relay.py` | 见文末配套 Skill 仓库 |

### 提前开启（平板）

1. 设置 → 关于本机 → 版本信息 → 连点“版本号” 7 次，开开发者模式。
2. 设置 → 系统与更新 → 开发者选项：打开 **USB 调试**、**OEM 解锁**。
3. USB 连电脑，弹窗勾选“一律允许”→ 确定。`adb devices` 能看到设备。

## 二、解锁 Bootloader（ColorOS 17 也能解锁）

### 2.1 为什么 ColorOS 17 还能解锁

ColorOS 17 收紧的是**原厂 ABL 的解锁开关**（`fastboot flashing unlock` 会被拒绝），但没有堵住这条路：

1. Shark（`base.apk`）+ KernelSU 拿到**临时 root**；
2. 用 root 把 1 MiB 的**工程 ABL** `abl_ubl.img` 直接 `dd` 写进 `abl_a` 和 `abl_b`（`/dev/block/sde8`、`/dev/block/sde44`）；
3. 重启进入工程 ABL 的 fastboot，此时 `fastboot flashing unlock` 畅通无阻。

解锁在设备本地完成，不需要联网审批。前提是能拿到临时 root（Shark 当前可用）。

### 2.2 操作步骤

1. 运行“秒解锁”工具，按提示点“获取临时 Root”。平板弹出 Shark 授权时点允许；如果第一次报 `exit=13 / KernelSU module not loaded`，**再点一次**即可。
2. 工具写入工程 ABL 后自动进 fastboot 并执行 `fastboot flashing unlock`。平板屏幕按 **音量下选中 UNLOCK → 电源键确认**。
3. 平板自动清盘重启，停在 Android 欢迎向导：一路跳过（不用登账号、不用连 Wi-Fi），重新到开发者选项打开 **USB 调试**。
4. 验证：`adb reboot bootloader` 后执行 `fastboot getvar current-slot` / `fastboot getvar unlocked`，应看到 `unlocked: yes`。

### 2.3 立刻备份原厂 ABL（救砖用）

```powershell
adb shell "su -c 'dd if=/dev/block/by-name/abl_a of=/sdcard/stock_abl_a.img'"
adb shell "su -c 'dd if=/dev/block/by-name/abl_b of=/sdcard/stock_abl_b.img'"
adb pull /sdcard/stock_abl_a.img  tools\unlock-backup\
adb pull /sdcard/stock_abl_b.img  tools\unlock-backup\
```

`abl_ubl.img` 参考哈希：SHA-256 `2ecda4c71c893b27863aade8c74d273720a94ef0b89188dc9cb4d313ccf20a72`，大小必须 1,048,576 字节（这是 SM8750/8E 专用，**千万别刷 8E5 / SM8850 的包**，会直接变砖）。

## 三、把 B 槽切回 A 槽（官方全量包「本地安装」法）

安装器要求 `current-slot: a`，但解锁或 OTA 后平板常停在 B 槽。**绝不能 `fastboot --set-active=a` 硬切**（A 槽可能没有完整系统），正确做法是用官方完整包做一次本地安装。

### 3.1 确认槽位

```powershell
adb shell getprop ro.boot.slot_suffix      # 输出 _b 就是 B 槽
# 或 fastboot 下：fastboot getvar current-slot
```

### 3.2 查同版本全量包

用 `oplus_ota_v3.py`（或 GitHub 上的 OTA-Pulse）查询 `OPD2413` 当前版本的升级包。本次查询结果（节选）：

- 版本名：`OPD2413_17.0.1.200(CN01)`
- 目标版本：`OPD2413_11.F.38_2380_202612062325`
- 包大小：8,791,822,864 字节，`manualUrl` 可带 Cookie 直下

> 注意：官方 zip 文件名里的 32 位十六进制是服务器 UUID，**不是** MD5；要校验 zip 内 `payload_properties.txt` 的 `FILE_HASH` 或直接看 `payload.bin` 的 SHA-256。

### 3.3 本地安装

```powershell
adb push <全量包.zip> /sdcard/
```

平板：设置 → 软件更新 → 右上角菜单 → **本地安装** → 选择该 zip → 立即安装。

- 若“本地安装”是灰色：先断开 Wi-Fi，再进 设置 → 应用 → 软件更新 → 存储 → 清除数据，重新进即可点亮。
- 等待安装完成（约十几分钟），平板自动重启。

### 3.4 ColorOS 17 的两个坑与修复

实测发现本地安装完成后：

1. **原厂 ABL 被写回了 `abl_a`**（工程 ABL 没了，fastboot 下部分操作被收回）；
2. **槽位仍是 B**（没有自动切槽）。

修复：再装一次 Shark/KernelSU 拿临时 root：

```powershell
adb push abl_ubl.img /sdcard/
adb shell "su -c 'dd if=/sdcard/abl_ubl.img of=/dev/block/by-name/abl_a'"
adb shell "su -c 'sync'"
adb shell "su -c 'update_engine_client --switch_slot=true --metadata=/data/misc/update_engine/prefs/manifest-bytes --follow'"
```

重启到 bootloader，验证三项硬指标：

```powershell
fastboot getvar is-userspace     # no
fastboot getvar current-slot     # a
fastboot getvar unlocked         # yes
```

> 如果 root 掉了（dd 成功后重启仍显示 B 槽），再取一次临时 root 重跑 `update_engine_client ... --switch_slot=true` 即可。

## 四、启动 installer 并读懂串口协议

### 4.1 启动内存安装环境

```powershell
fastboot -s <SERIAL> boot tools\installer.img
```

只加载到内存，不写盘。启动后平板不再出 adb，而是枚举一个 **USB ACM 串口**（Windows 设备管理器里 `USB\VID_1D6B&PID_0104\<SERIAL>`，一般是 `COM10`，波特率 115200 8N1，root shell）。

> 不要 `fastboot erase boot_a`，不要在 `is-userspace: yes`（fastbootd）里 `fastboot boot`。

### 4.2 串口协议（关键）

社区 skill 的 `rescue_serial_reboot.py` 发的是 `R1 ...` 令牌，实测**没反应**。把 `installer.img` 的 ramdisk 解包出来读源码（`/bin/installer-server`、`/opt/erhai/src/tools/installer/*.py`）才发现正确格式：

```text
发送：I<数字> <shell 命令>\n        # I 后必须紧跟数字，例：I200 echo alive
回显：\nBEGIN I200\n<输出>\nEND I200 0\n
```

每条命令都是 root，走 `/bin/sh -c`。配套 `serial_cmd.ps1` 用法：

```powershell
.\serial_cmd.ps1 -Cmd 'echo alive; cat /proc/uptime' -TokenNum 200 -TimeoutSec 30
```

常用只读巡检：

```sh
cat /etc/installer-board          # DISK=/dev/disk/internal、SESSION_SECONDS=900
erhai-net status
cat /proc/mounts; df -h
sgdisk -p /dev/sda | head -40     # 主盘 235 GiB：14 super 15 userdata 16 macos_esp 17 macos_nvram 18 macos
sgdisk -p /dev/sde | head -100    # boot LUN 2.4 GiB：8 abl_a 12 boot_a 44 abl_b
```

### 4.3 会话保活（重要）

- 每次串口命令都会刷新 `/run/installer-active` 并创建 `/run/installer-host`；**900 秒**（15 分钟）内没有新命令，init 就会 `sync` 后自动 `reboot-bootloader`（回到 fastboot，装机内容不丢）。
- **不要用 `touch /run/installer-hold` 保活！** 这个文件会让收尾的 `boot_slot.py` 直接退出（详见第六节坑 1）。保活只需每 10 分钟内发一次串口命令。

## 五、让 installer 联网（Wi-Fi + DNS + 时钟 + 电脑中继）

```sh
erhai-net scan
erhai-net connect -- '<SSID>' '<Wi-Fi密码>'      # WPA3 也能连
cat /proc/net/wireless                            # 或 erhai-net status，状态 COMPLETED
echo nameserver 223.5.5.5 > /run/resolv.conf     # DHCP 没给 DNS 时手动补（/etc/resolv.conf 是软链）
date -u -s "2026-12-29 11:32:00"                  # 时钟不准会导致 TLS 失败
```

时钟可取 HTTP Date 头：

```sh
curl -sI http://captive.apple.com | grep -i '^date:'
```

### 电脑端 HTTP 中继（加速 13.8 GB 下载）

直连 GitHub 只有 KB/s 级，Apple CDN 也不稳。在电脑上跑 `pc_relay.py`：

```powershell
python pc_relay.py --port 17897 --clash 127.0.0.1:7897 --log relay.log
```

- GitHub 域名（github.com / githubusercontent.com 等）→ 本机代理 `127.0.0.1:7897`
- 其余（Apple CDN）→ 电脑直连

平板侧把 `http_proxy` / `https_proxy` 指向 `http://<电脑局域网IP>:17897`（Windows 开移动热点时通常是 `192.168.137.1:17897`）。实测安装器 8 并发 Range 下约 5–14 MB/s（峰值 13.7 MB/s）；瓶颈在出口总带宽，电脑端叠额外并发测速不会更快，只会抢带宽。

## 六、自动装机（替代触控 UI）

触控界面（`erhai-setup` + `erhai-installer-ui`）默认要人手点。想无人值守，把 `drive_installer.py` 传到平板 `/tmp/`，串口里运行：

```sh
INSTALLER_PSK='<Wi-Fi密码>' python3 /tmp/drive_installer.py \
    --ssid '<SSID>' --proxy 192.168.137.1:17897 &
```

它的动作顺序与触控 UI 完全一致：`mode=install` → `layout=macos, sizes={}, region=zh_CN`（默认分区：userdata 16 GiB + macos ~204 GiB）→ `default_account`（`erhai` / 默认密码 `yzddmr6`）→ `use_proxy()` → `confirm`。之后把每条状态消息写到 `/tmp/drive_state.json`，日志 `/tmp/drive.log`。查看进度：

```sh
cat /tmp/drive_state.json; echo; tail -5 /tmp/drive.log
```

两个关键 hack（脚本已内置）：

1. `setup_server.HOST = '/tmp/never-host-flag'`：否则只要串口发过命令，UI 逻辑会以为“主机在接管”，把所有动作吞成 host_busy 画面。
2. 不要创建 `/run/installer-hold`（见下文坑 1）。

### 手动触控装机的对应选项

| 界面 | 选择 |
| --- | --- |
| 模式 | 安装（全新安装） |
| 布局 | `macos`（单系统）或 `Android + macOS`（双系统） |
| 大小 | 不调 = 默认（256 GB 单系统：userdata 16 GiB，macos 约 204 GiB） |
| 地区 | 简体中文 · 中国大陆 |
| 账户 | 默认 `erhai` / `yzddmr6`（装完必须改） |

### 实测时间线（UTC）

| 时间 | 状态 |
| --- | --- |
| 11:37 | confirm 启动，check → partition 很快完成 |
| 12:03 | 下载约 30%（总量 13.87 GB，8 并发 Range） |
| 12:06:52 | 下载完成，进入 assemble 组装 38% |
| 12:08–12:12 | 组装 44% → 67% |
| 12:16:03 | 进入 boot 阶段：ESP 写完，`flash boot_a (/dev/sde12): 100663296 bytes written and read back` |
| 12:16:04 | 报错 `RuntimeError`（见坑 1，已修复） |

## 七、踩坑复盘：`/run/installer-hold` 导致最后一步失败

### 现象

界面状态变为：

```json
{"screen":"error","step":"boot","detail":"RuntimeError","log":"EFI/erhai-installer/install.log"}
```

此时一切写盘都已完成（系统盘、ESP、boot_a 回读校验通过），只在最后标记 `boot_a` 时失败。

### 根因

`boot_slot.py` 的 `main()` 第一段：

```python
hold = shell.path('/run/installer-hold')
if hold.exists():
    sys.exit(hold.read_text())
```

之前为了防会话超时 `touch /run/installer-hold` 创建了一个**空文件**，`sys.exit('')` 就是退出码 1 且没有任何输出，上层 `channel.run` 抛 `RuntimeError('')`。

### 修复（不必重装！）

```sh
umount /mnt/esp 2>/dev/null; rm -f /run/installer-hold
python3 /opt/erhai/src/tools/installer/boot_slot.py /dev/disk/internal16
# 期望输出：boot_a marked as started successfully in both copies of the GPT;
#          the sectors before are on the ESP in EFI/erhai-installer/backup/lun4-gpt

blockdev --setrw /dev/disk/internal
mount -t vfat /dev/sda16 /mnt/esp
rm -f /mnt/esp/EFI/erhai-installer/state.json
sync; umount /mnt/esp
```

然后重启平板（长按电源键 12–15 秒，或等 900 秒会话超时进 bootloader 后长按电源）。

### 其他注意

- **区分两块盘**：`/dev/sda`（=`/dev/disk/internal`，235 GiB 主盘）和 `/dev/sde`（2.4 GiB boot LUN，`abl_a`=sde8、`boot_a`=sde12、`abl_b`=sde44）。把 `boot_a` 刷到 `sda` 上必砖。
- `/dev/disk/by-partlabel/*` 只在开机时为当时存在的分区创建，新建的 `macos_esp` 没有软链，直接用 `/dev/sda16`。
- 如果 `boot_slot.py` 只打印 `WARNING boot_a is not marked ...`（exit 0）：ABL 只给 A 槽 7 次启动机会，补救方法是 `fastboot --set-active=a && fastboot reboot`。
- 触控 UI 被 kill 后屏幕会一直停在“电脑正在操作此平板”，这不是卡死，以串口状态为准。
- 若重启命令被所在平台拦截：手动长按电源键，或等会话超时自动回 bootloader。

## 八、首次进入 macOS

重启后 ABL 从 A 槽的 `boot_a` 启动 macOS 引导链，出现启动菜单选 **macOS**（或自动进入）。按安装时的地区/账户自动设置。

首次进入桌面建议：

1. **立刻改密码**：终端执行 `passwd`（默认 `erhai` / `yzddmr6`）。
2. `sw_vers` 确认版本；系统设置 → 电池 打开充电上限 80%（旁路供电，护电池）。
3. **留好备份**：电脑上的 `tools/unlock-backup/` 和 ESP 里的 `EFI/erhai-installer/backup/`，不要删。
4. 已知现象：Apple Music 客户端跳歌 → 用 Chrome 打开 music.apple.com；麦克风底噪按上游 FAQ 处理。
5. 装好后不要再动分区表，也不要再让 Android 接收 ColorOS 更新。

## 九、常见问题

**Q1：ColorOS 17 不是锁了解锁吗？为什么还能解？**
A：锁的是原厂 ABL 的解锁开关，不是分区。秒解锁工具先取得临时 root，把工程 ABL 刷进 `abl_a/abl_b`，在工程 fastboot 下解锁。所以只要当前系统还能临时 root，就能解锁；反之若某版本彻底堵死提权，这条路就断了。

**Q2：解锁后失去保修吗？一加不是免费修变砖？**
A：解锁会清数据、通常失去原厂保修资格；能否免费修变砖取决于售后网点和证书状态，不保证。所以原厂 ABL 备份和全量包要留好。

**Q3：下载太慢怎么办？**
A：优先保证平板到电脑的局域网链路，再用电脑中继分流 GitHub / Apple CDN；换手机热点上行通常更快。多线程叠测速没用，瓶颈是总出口。

**Q4：本地安装后还需要再 root 吗？**
A：需要，ColorOS 17 会写回原厂 ABL 且不切槽；再取临时 root 重新 dd 工程 ABL，然后 `update_engine_client --switch_slot=true` 切槽。

**Q5：中途断电会怎样？**
A：重进 fastboot 执行 `fastboot boot installer.img`，安装器会复用缓存续装。但别在写 GPT / 刷 boot_a 那几秒断电。

**Q6：为什么我 touch 了 `/run/installer-hold` 反而报错？**
A：见第六节，它的用途是“GPT 损坏时冻结会话”，不是保活用的。保活请靠串口命令。

## 十、资源链接

- 上游项目（固件/安装器/文档）：https://github.com/yzddmr6/onepluspad-2pro-macos
- 上游文档：`docs/INSTALL.md`、`docs/AGENT-INSTALL.md`、`docs/FAQ.md`
- 社区 Skill（通用流程与脚本）：https://github.com/zh1796798404-afk/oneplus-oppo-pad-macos-skill
- 解锁工具原帖（酷安）：https://www.coolapk.com/feed/75480547?s=NGUyMDgxNDhjMjFkYmc2YjI2NWQ1YXoa1675
- OTA v3 接口参考（OTA-Pulse）：https://github.com/RemuruSama/OTA-Pulse
- Apple IPSW（安装器锁定）：`UniversalMac_27.3.1_26C91_Restore.ipsw`
- 本文配套 AI Skill：https://github.com/xiaohao8/oneplus-pad2pro-macos-practice

配套 Skill 仓库结构：

```text
oneplus-pad2pro-macos-practice/
├── SKILL.md                              实战全流程（解锁/切槽/串口/自动装机/避坑）
├── references/
│   ├── session-2026-12-29-replay.md      时间线、校验值、错误复盘
│   ├── serial-protocol-and-commands.md   串口协议 + 命令速查
│   ├── resources-and-links.md            链接与本地文件清单
│   └── post-install-and-faq.md           装后设置与常见问题
└── scripts/
    ├── serial_cmd.ps1                    串口令牌命令
    ├── drive_installer.py                自动装机驱动（PSK 走环境变量）
    └── pc_relay.py                       电脑端 HTTP 分流中继
```