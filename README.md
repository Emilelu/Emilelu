<p align="center">
  <b>English</b> · <a href="README.zh-CN.md">简体中文</a>
</p>

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/hero-phone-en-dark.png">
  <source media="(max-width: 600px)" srcset="assets/hero-phone-en-light.png">
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-en-dark.png">
  <img src="assets/hero-en-light.png" width="100%" alt="Emilelu — firmware rescue, driver work, single-file web tools. I bring unbootable machines back, and ship tools as one file.">
</picture>

<p align="center">
  <a href="https://emilelu.github.io/?utm_source=github&utm_medium=profile"><b>emilelu.github.io</b></a> &nbsp;·&nbsp;
  <a href="#selected-work">Selected work</a> &nbsp;·&nbsp;
  <a href="#all-repositories">All repositories</a> &nbsp;·&nbsp;
  <a href="https://github.com/Emilelu/Emilelu/issues">Contact</a>
</p>

## Selected work

<a href="https://github.com/Emilelu/Hackintosh-EFI-Lenovo-Legion-R7000-2020-Legion5-15ARH05-Ryzen-7-4800H"><picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/work-hackintosh-phone-en-dark.png">
  <source media="(max-width: 600px)" srcset="assets/work-hackintosh-phone-en-light.png">
  <source media="(prefers-color-scheme: dark)" srcset="assets/work-hackintosh-en-dark.png">
  <img src="assets/work-hackintosh-en-light.png" width="100%" alt="Hackintosh · OpenCore EFI — macOS 15 / 26 on the R7000 2020. NVIDIA GTX 1650 dGPU-only, macOS 15 Sequoia and 26 Tahoe, AirDrop working. View repository.">
</picture></a>

<a href="https://github.com/Emilelu/Project-Banager"><picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/work-pbm-phone-en-dark.png">
  <source media="(max-width: 600px)" srcset="assets/work-pbm-phone-en-light.png">
  <source media="(prefers-color-scheme: dark)" srcset="assets/work-pbm-en-dark.png">
  <img src="assets/work-pbm-en-light.png" width="100%" alt="PBM · Single-file web app — every anime you follow, in one HTML file. SQLite in the browser: weekly calendar, progress, ratings, Excel import/export. View repository.">
</picture></a>

<a href="https://github.com/Emilelu/ocat-plus-plus"><picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/work-ocat-phone-en-dark.png">
  <source media="(max-width: 600px)" srcset="assets/work-ocat-phone-en-light.png">
  <source media="(prefers-color-scheme: dark)" srcset="assets/work-ocat-en-dark.png">
  <img src="assets/work-ocat-en-light.png" width="100%" alt="OCAT++ · Browser SQLite — sentences from your collection, exported to Anki. Single-file React app: direct SQLite, kana readings, word lookup, CSV / Anki export, phone sync. View repository.">
</picture></a>

<a href="https://github.com/Emilelu/lenovo-dmi-rescue"><picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/work-dmi-phone-en-dark.png">
  <source media="(max-width: 600px)" srcset="assets/work-dmi-phone-en-light.png">
  <source media="(prefers-color-scheme: dark)" srcset="assets/work-dmi-en-dark.png">
  <img src="assets/work-dmi-en-light.png" width="100%" alt="BIOS Rescue · Python CLI — get DMI back after a bad BIOS flash. Move MTM, serial, UUID and OA3 key from an old backup to a bricked machine — SPI splice or UEFI scripts. View repository.">
</picture></a>

**Try them online:** [PBM](https://emilelu.github.io/Project-Banager/?utm_source=github&utm_medium=profile) · [OCAT++](https://emilelu.github.io/ocat-plus-plus/?utm_source=github&utm_medium=profile) · [Bunpō · Japanese grammar](https://emilelu.github.io/BunpoNotes/?utm_source=github&utm_medium=profile) · [日本語ノート](https://emilelu.github.io/nihongo/?utm_source=github&utm_medium=profile)

## Things you can copy

- **[amdxhci-preflight](https://github.com/Emilelu/amdxhci-preflight)** — Preflight kext for AMD hackintosh xHCI boot hangs: resets the controller to a known state before `AppleUSBXHCIPCI` binds, then steps aside.
- **[PC611Probe](https://github.com/Emilelu/PC611Probe)** — SK hynix PC611 NVMe MSI-X fix for macOS 11–26.
- **[nv-dsc-handshake-fix](https://github.com/Emilelu/nv-dsc-handshake-fix)** — Byte-patch workaround for NVIDIA DisplayPort DSC cold-boot handshake failures, with the full test history.
- **[RealtekBTPatcher](https://github.com/Emilelu/RealtekBTPatcher)** — Realtek RTL8821CE Bluetooth fixes for macOS Tahoe (26.x): BLE HID pairing stall and power-off hang.
- **[redmi-ax3000-immortalwrt-nss](https://github.com/Emilelu/redmi-ax3000-immortalwrt-nss)** — Redmi AX3000 (RA81) ImmortalWrt NSS flashing and tuning notes, with sanitized config templates.
- **[dsh-lean-seed](https://github.com/Emilelu/dsh-lean-seed)** — DeepSeek Harness plugin: trims old turns' stream deltas at session restore to cut Host heap use.

## How I work

- **Evidence first.** Dumps, ioreg and logs on the table; a result only counts when it reproduces.
- **One variable at a time.** Every version gets a record and a rollback; failed attempts are written down too.
- **Turn every fix into a tool.** Next time it is a single command.

## Timeline

- **2020.02** — PBM starts as an Excel sheet; six years later it is still a single HTML file.
- **2025.08** — The OpenCore EFI repository for the Lenovo Legion R7000 2020 is created.
- **2026** — firmware rescue and driver work: amdxhci-preflight, PC611Probe, nv-dsc-handshake-fix, lenovo-dmi-rescue, OCAT++, and more.

## All repositories

Every public, non-archived repository — 40 in total, forks included.

### Hackintosh, EFI & GPU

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

### Firmware, BIOS & hardware notes

- **[lenovo-dmi-rescue](https://github.com/Emilelu/lenovo-dmi-rescue)** — Recover Lenovo DMI (MTM / serial / UUID / OA3 key) after a bad BIOS flash — SPI splice or in-place UEFI scripts, zero dependencies.
- **[Lenovo-Legion-R7000-2020-Windows-7-8.1](https://github.com/Emilelu/Lenovo-Legion-R7000-2020-Windows-7-8.1)** — Windows 7 / 8.1 / 10 LTSB 2016 compatibility database, drivers, boot and test records for the Legion R7000 2020 (82B6).

### Web tools

- **[Project-Banager](https://github.com/Emilelu/Project-Banager)** — PBM: every anime you follow in one HTML file. SQLite in the browser, weekly calendar, progress, ratings, Excel import/export; since 2020.
- **[ocat-plus-plus](https://github.com/Emilelu/ocat-plus-plus)** — OCAT++: browser SQLite collection viewer and Anki exporter — search, kana readings, word lookup, CSV / Anki export, phone sync.
- **[BunpoNotes](https://github.com/Emilelu/BunpoNotes)** *(fork of Bokjan/BunpoNotes)* — Bunpō Notes, a Japanese grammar notes site.
- **[NetLearner](https://github.com/Emilelu/NetLearner)** *(fork of StevenJoe619/NetLearner)* — CCNA / CCNP study platform with AI-generated questions, pure frontend.
- **[emilelu.github.io](https://github.com/Emilelu/emilelu.github.io)** — Personal web portal for the apps: PBM, 日本語ノート, Bunpō Notes, OCAT++, Lawbox Chronicle.

### Android, devices & routers

- **[UniXNU-mondrian](https://github.com/Emilelu/UniXNU-mondrian)** — UniXNU device support for the Redmi K60 (mondrian / SM8475). No longer maintained.
- **[mondrian-hyperos4-omk-alwaysstrong](https://github.com/Emilelu/mondrian-hyperos4-omk-alwaysstrong)** — Redmi K60 (mondrian) HyperOS 4 / Android 17: OhMyKeymint + AlwaysStrong/PIF + HMA configuration archive (sanitized public copy).
- **[dm1016-rtd1195-android-optimization](https://github.com/Emilelu/dm1016-rtd1195-android-optimization)** — 大麦盒子 DM1016 (Realtek RTD1195) Android 4.4 optimization and reverse-engineering notes.
- **[k62-a31s-android-optimization](https://github.com/Emilelu/k62-a31s-android-optimization)** — 嘉视丽 K62 (Allwinner A31s) Android 4.4.2 TV box optimization: performance, ADB, root shell, Kodi fix, debloat.
- **[MagiskOnWSA](https://github.com/Emilelu/MagiskOnWSA)** *(fork)* — Magisk root and Google Apps (OpenGApps) integrated into Windows Subsystem for Android.
- **[redmi-ax3000-immortalwrt-nss](https://github.com/Emilelu/redmi-ax3000-immortalwrt-nss)** — Redmi AX3000 (RA81) ImmortalWrt NSS flashing and tuning notes, with sanitized config templates.
- **[mi-r3-lede-ci](https://github.com/Emilelu/mi-r3-lede-ci)** — GitHub Actions build for Lean LEDE on Xiaomi Mi Router R3 (MT7620A NAND).

### DeepSeek Harness & plugins

- **[dsh-lean-seed](https://github.com/Emilelu/dsh-lean-seed)** — DSH plugin: trim old turns' stream deltas at session restore to cut Host heap use.
- **[dsh-purge](https://github.com/Emilelu/dsh-purge)** *(fork of L1daye/dsh-purge)* — Merged DSH build based on 1.17.1.
- **[awesome-dsh-plugin](https://github.com/Emilelu/awesome-dsh-plugin)** *(fork of awesome-dsh-plugin/awesome-dsh-plugin)* — A curated list of DeepSeek Harness plugins.
- **[plugins](https://github.com/Emilelu/plugins)** *(fork of magpie-community/plugins)* — Community-maintained OpenCode provider plugins for coding-plan subscriptions.
- **[magpie-plugin-xingchi](https://github.com/Emilelu/magpie-plugin-xingchi)** *(fork of 2228293026/magpie-plugin-xingchi)* — Magpie Xingchi plugin: browser login, multi-account, auto check-in, quota tracking, OpenAI Responses.
- **[raccoon-daily-claim](https://github.com/Emilelu/raccoon-daily-claim)** — SenseTime Raccoon daily 300-point auto claim: magpie plugin + Playwright sidecar.
- **[wex-stale-group-cleanup](https://github.com/Emilelu/wex-stale-group-cleanup)** — Offline cleanup for stale per-chatroom red-packet configs in WeXposed (微X模块 2.43).
- **[bili-toolkit](https://github.com/Emilelu/bili-toolkit)** *(fork of arisvia/bili-toolkit)* — Bilibili multi-account toolkit — roaming, soft logout keep-alive, VIP benefits, 4K / Dolby unlock.

### Creative

- **[murasaki-himawari-mv](https://github.com/Emilelu/murasaki-himawari-mv)** — Fan-made animated MV remake of "Murasaki no Himawari": 66 shots in the original's pale watercolor style.

### Profile

- **[Emilelu](https://github.com/Emilelu/Emilelu)** — This profile repository.

---

<sub>Images and figures come from the linked repositories; last checked 2026-12-23.</sub>
