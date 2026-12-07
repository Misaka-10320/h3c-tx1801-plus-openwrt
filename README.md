# H3C TX1801 Plus VER.A 刷 OpenWrt

一台 **H3C TX1801 Plus / VER.A / Bootrom 102** 从原厂 **TX1801PCV100R006L02** 安装了 **OpenWrt 25.12.6**。安装后重启，内核版本为 **6.12.112**，确认设备从闪存启动：系统使用 SquashFS，`/overlay` 使用 UBIFS。

本机刷写时没有拆壳或接串口，本文仅记录这条路径的实测结果。下面的操作步骤来自 [OpenWrt 上游记录的 TTL + TFTP 路线](https://github.com/openwrt/openwrt/commit/13308161788c98ae6cd48c22b13339fdb8c77130)，可从散热孔接串口，无需打开外壳。

## 准备与下载

- 在机身标签和原厂管理页核对型号、硬件版本和 Bootrom。本文只记录 TX1801 Plus 和上述样机版本，请勿混用 TX1800 Plus、TX1806 的镜像。
- 准备 3.3 V USB 转 TTL 适配器、细探针或杜邦线、一根网线、串口终端和 TFTP 服务。路由器用自己的电源供电，TTL 只接 GND、TX、RX，**不要接 VCC**。不确定接点或电平时先停下核对。
- 从原厂后台导出设置并保存在电脑上。网页导出的设置用于恢复配置，刷回原厂还需要本机的闪存分区备份。
- 下载机型标识为 **`h3c_tx1801-plus`**、平台为 **`ramips/mt7621`** 的官方镜像。可用 [OpenWrt Firmware Selector](https://firmware-selector.openwrt.org/) 查找机型。以下是本机验证过的 [25.12.6 官方下载目录](https://downloads.openwrt.org/releases/25.12.6/targets/ramips/mt7621/)。

| 镜像 | 用途 | OpenWrt 25.12.6 SHA-256 |
| --- | --- | --- |
| [initramfs-kernel.bin](https://downloads.openwrt.org/releases/25.12.6/targets/ramips/mt7621/openwrt-25.12.6-ramips-mt7621-h3c_tx1801-plus-initramfs-kernel.bin) | 通过 TFTP 启动临时系统 | `66c2bee24fbd97c2417ed41ea8ce0c849e4b8ecad3d6f5764524f1a1d4bbbc2f` |
| [squashfs-sysupgrade.bin](https://downloads.openwrt.org/releases/25.12.6/targets/ramips/mt7621/openwrt-25.12.6-ramips-mt7621-h3c_tx1801-plus-squashfs-sysupgrade.bin) | 从临时 OpenWrt 持久安装，或升级现有 OpenWrt | `74aedebb9e852101b49d0e5dbef3a2f92e7e8eede721331d8f28a30e9c61a7ac` |

在 PowerShell 的下载目录执行以下命令，逐个比对对应版本的官方 SHA-256。

```powershell
Get-FileHash -Algorithm SHA256 -Path .\openwrt-*-h3c_tx1801-plus-*.bin
```

25.12.6 的官方目录未提供此型号的 `factory` 镜像。不要从原厂网页上传这里的两种镜像。

## 首次安装：免拆壳，需串口

1. **准备 TFTP。** 将电脑用网线直连路由器的 LAN 口。电脑有线网卡设为 `192.168.124.99/24`，网关留空。把校验通过的 initramfs 镜像复制到 TFTP 根目录，重命名为 `initramfs.bin`。
2. **接串口。** 按[上游针脚图](https://lists.infradead.org/pipermail/lede-commits/2022-July/014832.html)核对 LAN3 下方散热孔的接点。GND 对接，路由器 TX 接适配器 RX、路由器 RX 接适配器 TX。串口设为 **115200**，8N1，无流控。
3. **引导临时系统。** 按上游说明从串口执行 `reboot`，确认后在启动时按 `0` 进入 U-Boot。确认看到 U-Boot 提示符，再依次执行：

   ```text
   tftp 0x80010000 192.168.124.99:initramfs.bin
   bootm 0x80010000
   ```

   确认 TFTP 完整传输再执行 `bootm`。启动后把电脑有线网卡改回 DHCP，查看默认网关，连接临时 OpenWrt。默认管理地址通常为 `192.168.1.1`。
4. **备份原厂分区。** 在临时 OpenWrt 执行 `cat /proc/mtd`。只有当实际分区显示 `mtd1` 是 `u-boot-env`、`mtd4` 是 `firmware` 时，才按上游示例使用以下命令。若名称或编号不符，先核对设备和分区表。

   ```sh
   dd if=/dev/mtd1 of=/tmp/u-boot-env.bin
   dd if=/dev/mtd4 of=/tmp/firmware.bin
   sha256sum /tmp/u-boot-env.bin /tmp/firmware.bin
   ```

   用 SCP 将两个文件复制到电脑，核对大小和 SHA-256。临时系统的 `/tmp` 会在重启后清空。条件允许时同时备份设备特有的引导和校准分区。先确认备份已下载，再写入启动设置。
5. **设置启动目标。** 确认分区表与上游说明一致、备份完整且临时系统能正常启动后，按上游流程恢复默认启动参数并选择第一固件槽。如果任一命令报错，先排查再刷写。

   ```sh
   fw_setenv bootargs
   fw_setenv bootflag 0
   ```

6. **写入 OpenWrt。** 在 LuCI 的 **系统 → 备份/升级 → 刷写固件**上传刚校验的 `squashfs-sysupgrade.bin`，首次安装取消保留设置。若改用 SSH 而不是 LuCI，在设定启动目标前先上传镜像到 `/tmp` 并执行 `sysupgrade -T /tmp/镜像文件名.bin` 验证，完成上一步后再执行 `sysupgrade -n /tmp/镜像文件名.bin`。实际命令中用上传后的文件名。镜像校验失败就停止。刷写期间保持供电，等设备自行重启。

## 刷后检查

电脑继续通过 LAN 访问，确认能打开 LuCI，设置管理员密码，再接回 WAN 并测试有线、2.4 GHz 和 5 GHz。可以通过 SSH 检查实际启动环境：

```sh
ubus call system board
grep -E 'squashfs|ubifs| /overlay ' /proc/mounts
```

重启后仍能访问 LuCI，系统版本正确，且看到 SquashFS 和持久的 UBIFS `/overlay`，即可确认已经落盘。以后设备已在运行 OpenWrt 时，备份配置后按 [OpenWrt 系统升级文档](https://openwrt.org/docs/guide-user/installation/generic.sysupgrade)使用对应的 sysupgrade 镜像。

## 无法启动或需要回原厂

- 如果系统能启动但后台无法访问，先用 LAN 直连、检查 DHCP 和管理地址。确认是 OpenWrt 配置问题时，可参考 [OpenWrt failsafe 和恢复说明](https://openwrt.org/docs/guide-user/troubleshooting/failsafe_and_factory_reset)。
- 若仍能进入 U-Boot，可按上游流程用 TFTP 启动官方 initramfs，检查分区和备份。刷回原厂请使用**这台设备自己的** `firmware`、`u-boot-env` 备份，并核对[上游原厂恢复步骤](https://lists.infradead.org/pipermail/lede-commits/2022-July/014832.html)的分区布局。样机已保存原厂备份，未实测刷回。
- OpenWrt 恢复出厂设置会重置 OpenWrt 的配置。恢复原厂 H3C 系统需要另外执行原厂固件恢复。
