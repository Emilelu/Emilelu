<p align="center">
  <a href="KEXTS.md">English</a> · <b>简体中文</b> · <a href="README.zh-CN.md">← 主页</a>
</p>

# macOS kexts

Emilelu 的 macOS kext / 驱动仓库索引。每个项目仍是独立仓库，这里只是入口，不存放代码。

## 自建 kext

| 仓库 | 说明 |
|---|---|
| [amdxhci-preflight](https://github.com/Emilelu/amdxhci-preflight) | AMD 平台黑苹果 xHCI 开机卡死的 preflight kext：在 `AppleUSBXHCIPCI` 绑定前把控制器整理成确定初态，然后让位。 |
| [PC611Probe](https://github.com/Emilelu/PC611Probe) | SK hynix PC611 NVMe 的 MSI-X 中断修复（macOS 11–26）。 |
| [RealtekBTPatcher](https://github.com/Emilelu/RealtekBTPatcher) | Realtek RTL8821CE 蓝牙在 macOS Tahoe（26.x）上的修复：BLE HID 配对卡死与开关挂起。 |
| [BlueToolFixup-Fix26](https://github.com/Emilelu/BlueToolFixup-Fix26) | BlueToolFixup 的 macOS 26.7 兼容修复。 |

## Fork 跟踪

| 仓库 | 上游 | 说明 |
|---|---|---|
| [RealtekBluetoothFirmware](https://github.com/Emilelu/RealtekBluetoothFirmware) | [Nguyen12345tt/RealtekBluetoothFirmware](https://github.com/Nguyen12345tt/RealtekBluetoothFirmware) | Realtek 蓝牙内核扩展（macOS），分支 `fix/rtl8821ce-tahoe-le-hid`。 |
| [BrcmPatchRAM](https://github.com/Emilelu/BrcmPatchRAM) | [acidanthera/BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM) | Broadcom RAMUSB 蓝牙固件上传 kext。 |
| [ForbiddenItlwm](https://github.com/Emilelu/ForbiddenItlwm) | [retropineaple/ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm) | 让 Intel Wi-Fi 支持 AirDrop。 |
| [nvidia-macos-driver](https://github.com/Emilelu/nvidia-macos-driver) | [nullmoth/nvidia-macos-driver](https://github.com/nullmoth/nvidia-macos-driver) | macOS Sequoia 上的 NVIDIA GeForce Metal 驱动；R7000 / GTX 1650 的改动在 `feat/r7000-vram-mode6`。 |

## 已归档

- [NootedRed](https://github.com/Emilelu/NootedRed) — AMD 核显 kext（已归档）。

## 相关

- [nv-dsc-handshake-fix](https://github.com/Emilelu/nv-dsc-handshake-fix) — NVIDIA DisplayPort DSC 冷启动握手失败的字节补丁（不是 kext）。
- [Hackintosh-EFI-Legion5-15ARH05-R7000-2020](https://github.com/Emilelu/Hackintosh-EFI-Legion5-15ARH05-R7000-2020) — R7000 2020（Legion 5 15ARH05）的 OpenCore EFI。
- [Hackintosh-EFI-HP-15s-dy0xxx](https://github.com/Emilelu/Hackintosh-EFI-HP-15s-dy0xxx) — HP 15s-dy0xxx 的 OpenCore EFI 与技术笔记。
- [Hackintosh-EFI-Lenovo-ZHAOYANG-E43A](https://github.com/Emilelu/Hackintosh-EFI-Lenovo-ZHAOYANG-E43A) — 联想昭阳 E43A 黑苹果。

---

[← Emilelu](https://github.com/Emilelu/Emilelu)
