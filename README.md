# 联想小新 Pro 16ACH 2021 · macOS Tahoe 26.7.1 EFI

基于 [nullmoth/1401](https://github.com/nullmoth/1401) 的个人实机配置和排障记录。适用参考机型为小新 Pro 16ACH 2021，重点是原装 RTL8852AE 无线网卡在 Tahoe 下的 Wi‑Fi、蓝牙和内置 SSD 启动。

## 硬件与系统

| 项目 | 实测配置 |
| --- | --- |
| CPU | AMD Ryzen 7 5800H，8 核 16 线程 |
| 核显 | Radeon Vega 8（Renoir） |
| 内存 | 16 GB |
| SSD | WD Blue SN580 1 TB |
| 无线网卡 | Realtek RTL8852AE，蓝牙 USB ID `0bda:4852` |
| 系统 | macOS Tahoe 26.7.1（25G241） |

## 实测结果

| 功能 | 结果 |
| --- | --- |
| 内置 SSD 启动 | 拔掉 U 盘后已进入桌面，系统确认加载 AirportRTW 2.3.1 |
| Wi‑Fi | 系统菜单可直接连接和联网，无需运行 `wifi.command` |
| 蓝牙 | U 盘试启动时确认可发现设备、连接已配对耳机，并与 Wi‑Fi 同时使用 |
| 内屏和显卡 | 2560 × 1600，系统报告 Metal 3，加载 NootedRed 0.9.0 |
| 内置音频 | 系统识别内置扬声器，加载 SimpleHDA 1.0.2 |

睡眠唤醒、外接显示、摄像头、AirDrop、接力以及其他机型没有系统性测试。公开包是实机 EFI 的脱敏 Tahoe 副本，原配置在实机验证，清理后的压缩包做了结构、驱动和隐私检查。

## 下载与部署

在 [Releases](https://github.com/dead1apple/xiaoxin-pro2021-macos26.7.1-efi/releases) 下载 EFI ZIP。解压后应看到 `EFI/BOOT/BOOTx64.efi` 和 `EFI/OC/config.plist`。

用 GenSMBIOS 或其他可信工具为自己的机器填写 `PlatformInfo → Generic` 下的 `SystemSerialNumber`、`MLB`、`SystemUUID` 和 `ROM`。机型保留 `MacBookPro16,2`。发布副本已清除这些标识和旧配置文件。

备份目前能用的 EFI，在独立 U 盘上测试。开机从 U 盘启动，确认能到桌面，再测试 Wi‑Fi 联网、蓝牙发现和耳机播放。以同一启动所加载的驱动为准，可以用 `kmutil showloaded | grep -Ei 'AirportRTW|BlueToolFixup|RealtekBluetoothFirmware'` 查看。

U 盘测试成功后，确认内置 SSD 的 EFI 分区并完整备份，再把验证过的配置迁移进去。保留一个可启动的 U 盘作为回退，关机拔掉 U 盘后验证 SSD 启动。双系统应保留其他系统的引导目录。

## RTL8852AE 排障记录

- 最初通过 `wifi.command` 联网。一次早期 AirportRTW 测试在关联 Wi‑Fi 6 时崩溃，表现为能到登录界面，随后整机卡死。两次崩溃栈都指向 `_rtw89_mac_set_he_obss_narrow_bw_ru`，可参考 [AirportRTW #8](https://github.com/souissiak1-maker/AirportRTW/issues/8)。
- 改用 AirportRTW 2.2.1 Tahoe 后，Wi‑Fi 恢复，但开启 Wi‑Fi 时蓝牙虽显示已打开，已配对耳机仍连接失败，设备发现也异常。
- [AirportRTW 2.3.1 Tahoe](https://github.com/souissiak1-maker/AirportRTW/releases/tag/V2.3.1) 恢复了 RTW89 的 Wi‑Fi / 蓝牙自动共存。实机通过 U 盘测试 Wi‑Fi 和蓝牙后，仅将新版 AirportRTW 迁移到内置 SSD。蓝牙搭配 RealtekBluetoothFirmware 1.0.2 和 BlueToolFixup 2.7.2，保留原来的 Tahoe USB 端口映射。
- 公开包以 Tahoe（Darwin 25.x）为目标。已移除两份仅用于旧系统的 Apple 兼容补丁文件及对应注入项。

## 来源与致谢

配置参考 [1401](https://github.com/nullmoth/1401)（[PolyForm Noncommercial 1.0.0](https://github.com/nullmoth/1401/blob/main/LICENSE)）。谢谢 1401、[OpenCore](https://github.com/acidanthera/OpenCorePkg)、[AirportRTW](https://github.com/souissiak1-maker/AirportRTW)、[BrcmPatchRAM / BlueToolFixup](https://github.com/acidanthera/BrcmPatchRAM) 和 [NootedRed](https://github.com/ChefKissInc/NootedRed) 的维护者。AirportRTW v2.3.1 对应源码位于上游 [V2.3.1 标签](https://github.com/souissiak1-maker/AirportRTW/tree/V2.3.1)，其他组件沿用各自的上游许可。

Required Notice: Copyright (c) 2026 NullMoth Systems (https://nullmothsystems.com)
