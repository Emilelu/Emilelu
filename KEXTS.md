<p align="center">
  <b>English</b> · <a href="KEXTS.zh-CN.md">简体中文</a> · <a href="README.md">← Profile</a>
</p>

# macOS kexts

Emilelu's macOS kext / driver repositories. Each project is still its own repository — this page is only the entry point.

## Own kexts

| Repository | What it does |
|---|---|
| [amdxhci-preflight](https://github.com/Emilelu/amdxhci-preflight) | Preflight kext for AMD hackintosh xHCI boot hangs: puts the controller into a known state before `AppleUSBXHCIPCI` binds, then steps aside. |
| [PC611Probe](https://github.com/Emilelu/PC611Probe) | SK hynix PC611 NVMe MSI-X interrupt fix for macOS 11–26. |
| [RealtekBTPatcher](https://github.com/Emilelu/RealtekBTPatcher) | Realtek RTL8821CE Bluetooth fixes for macOS Tahoe (26.x): BLE HID pairing stall and power-off hang. |
| [BlueToolFixup-Fix26](https://github.com/Emilelu/BlueToolFixup-Fix26) | BlueToolFixup with a macOS 26.7 compatibility fix. |

## Fork tracking

| Repository | Upstream | What it does |
|---|---|---|
| [RealtekBluetoothFirmware](https://github.com/Emilelu/RealtekBluetoothFirmware) | [Nguyen12345tt/RealtekBluetoothFirmware](https://github.com/Nguyen12345tt/RealtekBluetoothFirmware) | Realtek Bluetooth kernel extensions for macOS; branch `fix/rtl8821ce-tahoe-le-hid`. |
| [BrcmPatchRAM](https://github.com/Emilelu/BrcmPatchRAM) | [acidanthera/BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM) | Broadcom RAMUSB Bluetooth firmware upload kext. |
| [ForbiddenItlwm](https://github.com/Emilelu/ForbiddenItlwm) | [retropineaple/ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm) | AirDrop on Intel Wi-Fi. |
| [nvidia-macos-driver](https://github.com/Emilelu/nvidia-macos-driver) | [nullmoth/nvidia-macos-driver](https://github.com/nullmoth/nvidia-macos-driver) | Metal driver for NVIDIA GeForce cards on macOS Sequoia; the R7000 / GTX 1650 work lives on `feat/r7000-vram-mode6`. |

## Archived

- [NootedRed](https://github.com/Emilelu/NootedRed) — AMD iGPU kext for macOS (archived).

## Related

- [nv-dsc-handshake-fix](https://github.com/Emilelu/nv-dsc-handshake-fix) — Byte-patch workaround for NVIDIA DisplayPort DSC cold-boot handshake failures (not a kext).
- [Hackintosh-EFI-Legion5-15ARH05-R7000-2020](https://github.com/Emilelu/Hackintosh-EFI-Legion5-15ARH05-R7000-2020) — OpenCore EFI for the R7000 2020 (Legion 5 15ARH05).
- [Hackintosh-EFI-HP-15s-dy0xxx](https://github.com/Emilelu/Hackintosh-EFI-HP-15s-dy0xxx) — OpenCore EFI and technical notes for the HP 15s-dy0xxx.
- [Hackintosh-EFI-Lenovo-ZHAOYANG-E43A](https://github.com/Emilelu/Hackintosh-EFI-Lenovo-ZHAOYANG-E43A) — Lenovo ZHAOYANG E43A hackintosh.

---

[← Emilelu](https://github.com/Emilelu/Emilelu)
