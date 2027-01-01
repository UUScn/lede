# NanoPi R1 实机检查记录

2026-12-31，通过 SSH 只读检查 FriendlyARM NanoPi R1（Allwinner H3，1 GiB 内存）。
使用 [CI 52424462130](https://github.com/UUScn/lede/actions/runs/52424462130)
生成的 LEDE 25.12.7 镜像，版本为 `r0-d7e41278`，内核为 Linux 6.18.71。
系统从 SD 卡启动，板上另有 8 GB eMMC。

## 修复前的高优先级问题

| 项目 | 实机证据 | 源码检查 |
| --- | --- | --- |
| Wi-Fi | `brcmfmac` 已加载，固件和 AP6212 校准文件齐全。只有 `mmc0` 和 `mmc2`，SDIO 和无线设备列表为空。 | `pwrseq` 等待 RTC 的 `osc32k-out`，`1c10000.mmc` 随后一直等待。Cortex-A7 选择了 `RTC_DRV_SUN6I`，但合并后的内核配置关闭了它依赖的 `RTC_CLASS`。 |
| LAN 地址 | RTL8152 的硬件地址全零，驱动分配了随机地址。`/etc/board.json` 和 UCI 中 `eth1` 的 MAC 值均为单个 `:`。 | 没有找到板载 EEPROM。原脚本固定读取 `mmcblk1`，而 SD 卡是 `mmcblk0`，eMMC 是 `mmcblk2`。 |
| CPU 温控 | 温度传感器和调频驱动正常，设备树定义了降频映射。被动温控阈值为 80°C，临界阈值为 100°C，未注册任何 `cooling_device`。 | 合并后的配置开启了 `CPU_THERMAL`，但关闭了 `CPU_FREQ_THERMAL`。未做高温测试。 |

## 其他观察

- 两个网口均已识别。`eth1` 在约 70 分钟内有 59 次链路状态变化，收发错误计数均为零。需在网线和对端保持连接时复测，暂不能归因于 MAC 配置。
- GPIO 按键节点没有绑定驱动。蓝牙 UART 节点存在，系统缺少蓝牙支持。两项单独跟踪。
- 四核 CPU、温度传感器、看门狗、LED、SD 卡、eMMC 和 USB 存储驱动均已识别。未插入外部 USB 存储设备验证读写。

## 与 FriendlyARM 源码的对照

- FriendlyWrt 的 [R1 设备定义](https://github.com/friendlyarm/friendlywrt/blob/dc0d9dc877638c2107998c180e8741260a352a66/target/linux/sunxi/image/cortexa7.mk#L54-L62)同样使用 `brcmfmac` 和 Cypress 43430 SDIO 固件。[网口脚本](https://github.com/friendlyarm/friendlywrt/blob/dc0d9dc877638c2107998c180e8741260a352a66/target/linux/sunxi/base-files/etc/board.d/02_network#L32-L51)也在缺少 EEPROM 时假定存在 `mmcblk1`。该分支的 [sunxi 内核](https://github.com/friendlyarm/friendlywrt/blob/dc0d9dc877638c2107998c180e8741260a352a66/target/linux/sunxi/Makefile#L13) 为 6.12。
- 厂商 [H3 镜像脚本](https://github.com/friendlyarm/sd-fuse_h3/blob/master/build-kernel.sh#L26-L33)引用了另一套 4.14 内核。[默认配置](https://github.com/friendlyarm/linux/blob/ec36a7d5dfaa66f2b108114cc58ff2a3ddef26c6/arch/arm/configs/sunxi_defconfig#L1029)开启 RTC，[旧版 R1 设备树](https://github.com/friendlyarm/linux/blob/ec36a7d5dfaa66f2b108114cc58ff2a3ddef26c6/arch/arm/boot/dts/sun8i-h3-nanopi-r1.dts#L49-L55)给 Wi-Fi 上电留了 200 ms 延迟。[Linux 6.18 设备树](https://github.com/torvalds/linux/blob/v6.18/arch/arm/boot/dts/allwinner/sun8i-h3-nanopi-r1.dts#L46-L51)明确请求 RTC 输出的 32 kHz 时钟。本次保留 6.18 的设备树。

## 本分支修复及验证范围

- 在 sunxi Cortex-A7 的 Linux 6.18 配置中启用 `RTC_CLASS` 和 `CPU_FREQ_THERMAL`。用仓库的配置合并脚本和 Linux 6.18.71 的 ARM `olddefconfig` 对照验证，修复后的配置保留了 `RTC_DRV_SUN6I=y` 和 `CPU_FREQ_THERMAL=y`。CI 另行核对实际构建的 `kernel.config`。
- R1 优先读取有效的 EEPROM 地址。缺少 EEPROM 时保留 WAN 的硬件地址，优先用永久的 `eth0` 地址派生 LAN 地址，再按介质类型依次尝试 eMMC 和 SD 卡。没有可靠来源时跳过地址覆盖。升级脚本只替换 R1 上 `eth1` 的单个 `:`，保留手动配置。
- 已模拟验证不同存储组合、无效 EEPROM、LAN 与 WAN 地址区分和旧配置迁移。

## 2027-01-01 无线复测

实机运行 `r0-087d6b09`。已出现 `rtc0`、SDIO 设备和 `wlan0`，原有的两项驱动等待消失。温控设备列表中出现了 `cpufreq-cpu0`。

- **重复配置**。同一个 Wi-Fi 控制器 `1c10000.mmc` 的旧路径包含 `mmc1`，本次启动为 `mmc0`。原来的 `radio0` 找不到 PHY，`radio1` 在运行。现有的加密 AP 只关联了 `radio1`。R1 设备树缺少 MMC 别名，[内核分配主机编号](https://github.com/gregkh/linux/blob/v6.18.71/drivers/mmc/core/host.c)时使用空闲编号。路径变化触发了无线自动探测。
- **改名延迟**。客户端一度仍能看到旧名称。设备记录了三次 BSS 更新。启动约 330 秒后 SDIO 命令开始超时，约 377 秒时固件崩溃并自动恢复，PHY 从 `phy0` 变为 `phy1`。复查时 UCI、hostapd 和 `iw dev` 均为新名称，随后客户端也看到了新名称。没有证据证明改名导致崩溃。

后续改动固定 SD 卡为 `mmc0`、板载 Wi-Fi 为 `mmc1`、eMMC 为 `mmc2`。保留配置升级时，在 `10-wifi-detect` 前迁移旧路径，优先保留已配置的网络。无线配置节名可以继续叫 `radio1`，与内核编号无关。

板载热点改名时重新启动 AP，让 [brcmfmac](https://github.com/gregkh/linux/blob/v6.18.39/drivers/net/wireless/broadcom/brcm80211/brcmfmac/cfg80211.c#L5299-L5309) 重新下发 SSID。设备树编译、临时 UCI 配置迁移和模拟 hostapd 调用已验证。仍需用新镜像做下列实机复测。

## 新镜像复测清单

首次启动时保持网络隔离，通过有线连接检查无线加密设置。当前无线探测脚本在没有板级默认值时可能生成开放热点。

| 项目 | 检查方法 | 通过条件 |
| --- | --- | --- |
| RTC 与 SDIO | `ls /sys/class/rtc /sys/class/mmc_host /sys/bus/sdio/devices`，`cat /sys/kernel/debug/devices_deferred` | 出现 RTC、Wi-Fi 对应的 MMC 主机和 SDIO 设备，原有两项等待消失。 |
| 无线网络 | `iw phy`，`uci -q show wireless \| grep '=wifi-device$'` | 出现无线 PHY、无线配置和 LuCI 无线菜单。设置密码后验证客户端连接。 |
| 无线配置持久性 | 保留旧配置升级后，连续冷启动两次。用 `iw dev` 确认 PHY 编号，再用 `iwinfo nl80211 path phy0` 检查路径（按实际编号替换 `phy0`）。 | 板载 Wi-Fi 路径稳定包含 `mmc1`，加密和名称保留，不再新建默认热点。 |
| 热点改名 | 有线连接下修改 SSID 并应用，用另一台设备按同一 BSSID 重新扫描、连接。 | 无需重启整机即可看到新名称并连接。另查内核日志有无 SDIO 超时或固件崩溃。 |
| LAN | `cat /sys/class/net/eth1/address /sys/class/net/br-lan/address /sys/class/net/eth0/address` | 在同一块板上重启两次，LAN 地址合法、稳定，且与 WAN 不同。分别检查全新配置和保留旧配置的升级路径。 |
| 温控 | `cat /sys/class/thermal/cooling_device*/type`，`ls -l /sys/class/thermal/thermal_zone0/cdev*` | 可见 CPU 调频降温设备，且已绑定到 CPU 温区。无需加热板子。 |
