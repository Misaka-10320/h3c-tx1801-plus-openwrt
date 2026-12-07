# H3C TX1801 Plus VER.A 免拆、免串口刷 OpenWrt 实测

在一台 **H3C TX1801 Plus VER.A / Bootrom 102** 上，从原厂 **TX1801PCV100R006L02** 刷到 **OpenWrt 25.12.6**。电脑用以太网直连路由器，全程未打开外壳、未接 TTL，也未更换 Bootloader。刷写后已重启，确认系统从闪存启动。

| 项目 | 实测值 |
| --- | --- |
| 原厂型号与硬件 | H3C TX1801 Plus，VER.A |
| 原厂软件 | `TX1801PCV100R006L02` |
| Bootrom | `102` |
| OpenWrt | `25.12.6`，Linux `6.12.112` |
| OpenWrt 目标 | `ramips/mt7621`，`h3c_tx1801-plus` |
| 重启后的文件系统 | SquashFS 系统，UBIFS `/overlay` |

## 本机实际走过的流程

**原厂系统内备份 → 经网线临时启动 OpenWrt → 校验正式镜像并刷写 → 重启确认落盘。**

1. **原厂系统内先做备份。** 用网线连 LAN，使用本机管理权限，在已经取得的原厂维护 shell 中操作。先导出原厂网页配置，再备份本机的 Bootloader、启动环境、出厂校准区和两套原厂固件分区。备份文件保存到电脑并计算校验值。网页配置和闪存备份是两类文件，各自都保留。
2. **从电脑临时启动官方 OpenWrt。** 使用本机原有 Bootloader 的网络启动功能。先保存原始启动环境，再为这一次启动准备临时网络引导设置，写入后读回校验。重启时，由电脑上的 TFTP 服务提供官方 `initramfs-kernel.bin`。此时 OpenWrt 运行在内存中，可以先核对设备型号、有线连接和无线，正式系统尚未写入。
3. **在临时 OpenWrt 里校验，再持久安装。** 导出完整的原厂逻辑固件区备份，对下载的 `squashfs-sysupgrade.bin` 进行 SHA-256 和 `sysupgrade -T` 两项检查。根据该机型的启动要求恢复正常的闪存启动设置，再用 `sysupgrade` 写入官方镜像，并保留当时已在临时 OpenWrt 中配置的网络设置。
4. **重启确认。** 在新系统里核对设备型号和系统版本，确认 SquashFS 系统与 UBIFS `/overlay` 已挂载，管理页面可重新访问，网络配置也保留。

本文记录这台设备实际完成的过程。原厂阶段的前提是已有可用的维护 shell，普通网页管理权限不足以直接上传这里的 OpenWrt 镜像。受限维护入口的调用细节和本机启动环境文件未公开。其他硬件或原厂版本没有验证。

## 使用的官方镜像

两份文件均来自 [OpenWrt 25.12.6 的 ramips/mt7621 官方目录](https://downloads.openwrt.org/releases/25.12.6/targets/ramips/mt7621/)。

| 镜像 | 在本机的用途 | SHA-256 |
| --- | --- | --- |
| [h3c_tx1801-plus-initramfs-kernel.bin](https://downloads.openwrt.org/releases/25.12.6/targets/ramips/mt7621/openwrt-25.12.6-ramips-mt7621-h3c_tx1801-plus-initramfs-kernel.bin) | 经网线从内存临时启动 | `66c2bee24fbd97c2417ed41ea8ce0c849e4b8ecad3d6f5764524f1a1d4bbbc2f` |
| [h3c_tx1801-plus-squashfs-sysupgrade.bin](https://downloads.openwrt.org/releases/25.12.6/targets/ramips/mt7621/openwrt-25.12.6-ramips-mt7621-h3c_tx1801-plus-squashfs-sysupgrade.bin) | 从临时 OpenWrt 正式写入闪存 | `74aedebb9e852101b49d0e5dbef3a2f92e7e8eede721331d8f28a30e9c61a7ac` |

在 Windows PowerShell 核对下载文件：

```powershell
Get-FileHash -Algorithm SHA256 -Path .\openwrt-*-h3c_tx1801-plus-*.bin
```

设备进入临时 OpenWrt 后，可以把正式镜像上传到 `/tmp`，再确认它通过设备检查：

```sh
sysupgrade -T /tmp/openwrt-25.12.6-ramips-mt7621-h3c_tx1801-plus-squashfs-sysupgrade.bin
```

重启到正式系统后，在 OpenWrt 终端检查：

```sh
ubus call system board
grep -E 'squashfs|ubifs| /overlay ' /proc/mounts
```

原厂备份留在本机，未实测刷回原厂。机型的启动和分区要求可对照 [OpenWrt 上游支持记录](https://github.com/openwrt/openwrt/commit/13308161788c98ae6cd48c22b13339fdb8c77130)，该记录里的串口首刷流程未用于这台设备。
