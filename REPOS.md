<p align="center">
  <b>English</b> · <a href="REPOS.zh-CN.md">简体中文</a> · <a href="README.md">← Profile</a>
</p>

# All repositories

Every public, non-archived repository — 40 in total, forks included.

## Hackintosh, EFI & GPU

- **[Hackintosh-EFI-Lenovo-Legion-R7000-2020-Legion5-15ARH05-Ryzen-7-4800H](https://github.com/Emilelu/Hackintosh-EFI-Lenovo-Legion-R7000-2020-Legion5-15ARH05-Ryzen-7-4800H)** — OpenCore EFI for the Lenovo Legion R7000 2020 (Legion 5 15ARH05, Ryzen 7 4800H): macOS 15 / 26, NVIDIA GTX 1650 dGPU-only, AirDrop. ★ 11
- **[Hackintosh-EFI-HP-15s-dy0xxx](https://github.com/Emilelu/Hackintosh-EFI-HP-15s-dy0xxx)** — OpenCore EFI and technical notes for the HP 15s-dy0xxx (i7-8565U / UHD 620) on macOS Tahoe 26.7.2.
- **[Hackintosh-EFI-Lenovo-ZHAOYANG-E43A](https://github.com/Emilelu/Hackintosh-EFI-Lenovo-ZHAOYANG-E43A)** — Lenovo ZHAOYANG E43A hackintosh: Legacy BIOS → OpenDuet → OpenCore 1.0.8, multi-boot Windows + Lion 10.7 / El Capitan 10.11.
- **[amdxhci-preflight](https://github.com/Emilelu/amdxhci-preflight)** — Deterministic xHCI preflight for AMD hackintosh boot hangs: cleans firmware-left controller state, then hands the controller back to AppleUSBXHCIPCI.
- **[PC611Probe](https://github.com/Emilelu/PC611Probe)** — SK hynix PC611 NVMe MSI-X compatibility fix for macOS 11–26.
- **[PC711Probe](https://github.com/Emilelu/PC711Probe)** *(fork of hrx114514x/PC711Probe)* — Lilu plugin fixing SK hynix PC711 / BC711 NVMe kernel panics on macOS 11–15.
- **[nvidia-macos-driver](https://github.com/Emilelu/nvidia-macos-driver)** *(fork of nullmoth/nvidia-macos-driver)* — Metal driver for NVIDIA GeForce cards on macOS Sequoia; the R7000 / GTX 1650 work lives on `feat/r7000-vram-mode6`.
- **[NootedRed](https://github.com/Emilelu/NootedRed)** *(fork of ChefKissInc/NootedRed)* — AMD iGPU kext for macOS.
- **[nv-dsc-handshake-fix](https://github.com/Emilelu/nv-dsc-handshake-fix)** — Byte-patch workaround for NVIDIA DisplayPort DSC cold-boot handshake failures (4K 100 / 120 / 152 Hz), with the full test history.
- **[RealtekBTPatcher](https://github.com/Emilelu/RealtekBTPatcher)** — Realtek RTL8821CE Bluetooth fixes for macOS Tahoe (26.x): BLE HID pairing stall and power-off hang.
- **[RealtekAirPortRTWFix](https://github.com/Emilelu/RealtekAirPortRTWFix)** — AirPortRTW 1.3.1 Beta 4 patched to keep Realtek Bluetooth coexistence (plus upstream TX fixes).
- **[AirPort-RTW](https://github.com/Emilelu/AirPort-RTW)** *(fork of JoMei9019-real/AirPort-RTW)* — Native macOS IO80211 Wi-Fi driver for Realtek.
- **[BlueToolFixup-Fix26](https://github.com/Emilelu/BlueToolFixup-Fix26)** — BlueToolFixup with a macOS 26.7 compatibility fix.
- **[ForbiddenItlwm](https://github.com/Emilelu/ForbiddenItlwm)** *(fork of retropineaple/ForbiddenItlwm)* — AirDrop on Intel Wi-Fi.
- **[IntelBluetoothFirmware](https://github.com/Emilelu/IntelBluetoothFirmware)** *(fork of OpenIntelWireless/IntelBluetoothFirmware)* — Intel Bluetooth kernel extensions for macOS.
- **[BrcmPatchRAM](https://github.com/Emilelu/BrcmPatchRAM)** *(fork of acidanthera/BrcmPatchRAM)* — Broadcom RAMUSB Bluetooth firmware upload kext for macOS.

## Firmware, BIOS & hardware notes

- **[lenovo-dmi-rescue](https://github.com/Emilelu/lenovo-dmi-rescue)** — Recover Lenovo DMI (MTM / serial / UUID / OA3 key) after a bad BIOS flash — SPI splice or in-place UEFI scripts, zero dependencies.
- **[Lenovo-Legion-R7000-2020-Windows-7-8.1](https://github.com/Emilelu/Lenovo-Legion-R7000-2020-Windows-7-8.1)** — Windows 7 / 8.1 / 10 LTSB 2016 compatibility database, drivers, boot and test records for the Legion R7000 2020 (82B6).

## Web tools

- **[Project-Banager](https://github.com/Emilelu/Project-Banager)** — PBM: every anime you follow in one HTML file. SQLite in the browser, weekly calendar, progress, ratings, Excel import/export; since 2020.
- **[ocat-plus-plus](https://github.com/Emilelu/ocat-plus-plus)** — OCAT++: browser SQLite collection viewer and Anki exporter — search, kana readings, word lookup, CSV / Anki export, phone sync.
- **[BunpoNotes](https://github.com/Emilelu/BunpoNotes)** *(fork of Bokjan/BunpoNotes)* — Bunpō Notes, a Japanese grammar notes site.
- **[NetLearner](https://github.com/Emilelu/NetLearner)** *(fork of StevenJoe619/NetLearner)* — CCNA / CCNP study platform with AI-generated questions, pure frontend.
- **[emilelu.github.io](https://github.com/Emilelu/emilelu.github.io)** — Personal web portal for the apps: PBM, 日本語ノート, Bunpō Notes, OCAT++, Lawbox Chronicle.

## Android, devices & routers

- **[UniXNU-mondrian](https://github.com/Emilelu/UniXNU-mondrian)** — UniXNU device support for the Redmi K60 (mondrian / SM8475). No longer maintained.
- **[mondrian-hyperos4-omk-alwaysstrong](https://github.com/Emilelu/mondrian-hyperos4-omk-alwaysstrong)** — Redmi K60 (mondrian) HyperOS 4 / Android 17: OhMyKeymint + AlwaysStrong/PIF + HMA configuration archive (sanitized public copy).
- **[dm1016-rtd1195-android-optimization](https://github.com/Emilelu/dm1016-rtd1195-android-optimization)** — 大麦盒子 DM1016 (Realtek RTD1195) Android 4.4 optimization and reverse-engineering notes.
- **[k62-a31s-android-optimization](https://github.com/Emilelu/k62-a31s-android-optimization)** — 嘉视丽 K62 (Allwinner A31s) Android 4.4.2 TV box optimization: performance, ADB, root shell, Kodi fix, debloat.
- **[redmi-ax3000-immortalwrt-nss](https://github.com/Emilelu/redmi-ax3000-immortalwrt-nss)** — Redmi AX3000 (RA81) ImmortalWrt NSS flashing and tuning notes, with sanitized config templates.
- **[mi-r3-lede-ci](https://github.com/Emilelu/mi-r3-lede-ci)** — GitHub Actions build for Lean LEDE on Xiaomi Mi Router R3 (MT7620A NAND).

## DeepSeek Harness & plugins

- **[dsh-lean-seed](https://github.com/Emilelu/dsh-lean-seed)** — DSH plugin: trim old turns' stream deltas at session restore to cut Host heap use.
- **[dsh-purge](https://github.com/Emilelu/dsh-purge)** *(fork of L1daye/dsh-purge)* — Merged DSH build based on 1.17.1.
- **[awesome-dsh-plugin](https://github.com/Emilelu/awesome-dsh-plugin)** *(fork of awesome-dsh-plugin/awesome-dsh-plugin)* — A curated list of DeepSeek Harness plugins.
- **[plugins](https://github.com/Emilelu/plugins)** *(fork of magpie-community/plugins)* — Community-maintained OpenCode provider plugins for coding-plan subscriptions.
- **[magpie-plugin-xingchi](https://github.com/Emilelu/magpie-plugin-xingchi)** *(fork of 2228293026/magpie-plugin-xingchi)* — Magpie Xingchi plugin: browser login, multi-account, auto check-in, quota tracking, OpenAI Responses.
- **[raccoon-daily-claim](https://github.com/Emilelu/raccoon-daily-claim)** — SenseTime Raccoon daily 300-point auto claim: magpie plugin + Playwright sidecar.
- **[wex-stale-group-cleanup](https://github.com/Emilelu/wex-stale-group-cleanup)** — Offline cleanup for stale per-chatroom red-packet configs in WeXposed (微X模块 2.43).
- **[bili-toolkit](https://github.com/Emilelu/bili-toolkit)** *(fork of arisvia/bili-toolkit)* — Bilibili multi-account toolkit — roaming, soft logout keep-alive, VIP benefits, 4K / Dolby unlock.

## Creative

- **[murasaki-himawari-mv](https://github.com/Emilelu/murasaki-himawari-mv)** — Fan-made animated MV remake of "Murasaki no Himawari": 66 shots in the original's pale watercolor style.

## Other

- **[netease-cloud-music](https://github.com/Emilelu/netease-cloud-music)** *(fork of chaunsin/netease-cloud-music)* — NetEase Cloud Music Go client; branch `fix/fansgroup-remaining-upgrade-joined-groups`.

## Profile

- **[Emilelu](https://github.com/Emilelu/Emilelu)** — This profile repository.

---

<sub>Last checked 2026-12-23.</sub>
