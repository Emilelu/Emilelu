<p align="center">
  <a href="REPOS.md">English</a> · <b>简体中文</b> · <a href="README.zh-CN.md">← 主页</a>
</p>

# 全部仓库

所有 public 且未 archive 的仓库，共 40 个（含 fork）。

## Hackintosh、EFI 与 GPU

- **[Hackintosh-EFI-Lenovo-Legion-R7000-2020-Legion5-15ARH05-Ryzen-7-4800H](https://github.com/Emilelu/Hackintosh-EFI-Lenovo-Legion-R7000-2020-Legion5-15ARH05-Ryzen-7-4800H)** — 联想拯救者 R7000 2020（Legion 5 15ARH05，Ryzen 7 4800H）的 OpenCore EFI：macOS 15 / 26，NVIDIA GTX 1650 独显直连，AirDrop 可用。★ 11
- **[Hackintosh-EFI-HP-15s-dy0xxx](https://github.com/Emilelu/Hackintosh-EFI-HP-15s-dy0xxx)** — HP 15s-dy0xxx（i7-8565U / UHD 620）的 OpenCore EFI 与技术笔记，macOS Tahoe 26.7.2。
- **[Hackintosh-EFI-Lenovo-ZHAOYANG-E43A](https://github.com/Emilelu/Hackintosh-EFI-Lenovo-ZHAOYANG-E43A)** — 联想昭阳 E43A 黑苹果：Legacy BIOS → OpenDuet → OpenCore 1.0.8，多 Windows + Lion 10.7 / El Capitan 10.11。
- **[amdxhci-preflight](https://github.com/Emilelu/amdxhci-preflight)** — AMD 黑苹果 xHCI 开机卡死的确定性 preflight：整理固件残留状态后把控制器交还 AppleUSBXHCIPCI。
- **[PC611Probe](https://github.com/Emilelu/PC611Probe)** — SK hynix PC611 NVMe 的 MSI-X 兼容修复，macOS 11–26。
- **[PC711Probe](https://github.com/Emilelu/PC711Probe)** *(fork 自 hrx114514x/PC711Probe)* — 修复 SK hynix PC711 / BC711 NVMe 在 macOS 11–15 上的内核 panic。
- **[nvidia-macos-driver](https://github.com/Emilelu/nvidia-macos-driver)** *(fork 自 nullmoth/nvidia-macos-driver)* — macOS Sequoia 上的 NVIDIA GeForce Metal 驱动；R7000 / GTX 1650 的改动在 `feat/r7000-vram-mode6` 分支。
- **[NootedRed](https://github.com/Emilelu/NootedRed)** *(fork 自 ChefKissInc/NootedRed)* — macOS 的 AMD 核显 kext。
- **[nv-dsc-handshake-fix](https://github.com/Emilelu/nv-dsc-handshake-fix)** — NVIDIA DisplayPort DSC 冷启动握手失败的字节补丁，附完整验证记录（4K 100 / 120 / 152 Hz）。
- **[RealtekBTPatcher](https://github.com/Emilelu/RealtekBTPatcher)** — Realtek RTL8821CE 蓝牙在 macOS Tahoe（26.x）上的修复：BLE HID 配对卡死与开关挂起。
- **[RealtekAirPortRTWFix](https://github.com/Emilelu/RealtekAirPortRTWFix)** — 修补 AirPortRTW 1.3.1 Beta 4 以保留 Realtek 蓝牙共存（并带上游 TX 修复）。
- **[AirPort-RTW](https://github.com/Emilelu/AirPort-RTW)** *(fork 自 JoMei9019-real/AirPort-RTW)* — Realtek 的原生 macOS IO80211 Wi-Fi 驱动。
- **[BlueToolFixup-Fix26](https://github.com/Emilelu/BlueToolFixup-Fix26)** — 加了 macOS 26.7 兼容修复的 BlueToolFixup。
- **[ForbiddenItlwm](https://github.com/Emilelu/ForbiddenItlwm)** *(fork 自 retropineaple/ForbiddenItlwm)* — 让 Intel Wi-Fi 支持 AirDrop。
- **[IntelBluetoothFirmware](https://github.com/Emilelu/IntelBluetoothFirmware)** *(fork 自 OpenIntelWireless/IntelBluetoothFirmware)* — Intel 蓝牙内核扩展。
- **[BrcmPatchRAM](https://github.com/Emilelu/BrcmPatchRAM)** *(fork 自 acidanthera/BrcmPatchRAM)* — Broadcom RAMUSB 蓝牙固件上传 kext。

## 固件、BIOS 与硬件笔记

- **[lenovo-dmi-rescue](https://github.com/Emilelu/lenovo-dmi-rescue)** — 刷坏 BIOS 后从旧备份找回联想 DMI（MTM / 序列号 / UUID / OA3 key）：编程器拼接或 UEFI 脚本原地写回，零依赖。
- **[Lenovo-Legion-R7000-2020-Windows-7-8.1](https://github.com/Emilelu/Lenovo-Legion-R7000-2020-Windows-7-8.1)** — 拯救者 R7000 2020（82B6）的 Windows 7 / 8.1 / 10 LTSB 2016 兼容性数据库、驱动、启动与测试记录。

## 网页工具

- **[Project-Banager](https://github.com/Emilelu/Project-Banager)** — PBM：一个 HTML 文件装下所有追番。浏览器里的 SQLite、周历、进度、评分、Excel 导入导出；2020 年至今。
- **[ocat-plus-plus](https://github.com/Emilelu/ocat-plus-plus)** — OCAT++：浏览器端 SQLite 收藏夹与 Anki 导出——搜索、假名注音、划词查词、CSV / Anki 导出、手机同步。
- **[BunpoNotes](https://github.com/Emilelu/BunpoNotes)** *(fork 自 Bokjan/BunpoNotes)* — Bunpō Notes 日语语法笔记站。
- **[NetLearner](https://github.com/Emilelu/NetLearner)** *(fork 自 StevenJoe619/NetLearner)* — CCNA / CCNP 学习平台，AI 动态生成试题，纯前端。
- **[emilelu.github.io](https://github.com/Emilelu/emilelu.github.io)** — 个人应用导航站：PBM、日本語ノート、Bunpō Notes、OCAT++、Lawbox Chronicle。

## Android、设备与路由器

- **[UniXNU-mondrian](https://github.com/Emilelu/UniXNU-mondrian)** — Redmi K60（mondrian / SM8475）的 UniXNU 设备支持。已弃坑，不再维护。
- **[mondrian-hyperos4-omk-alwaysstrong](https://github.com/Emilelu/mondrian-hyperos4-omk-alwaysstrong)** — Redmi K60（mondrian）HyperOS 4 / Android 17：OhMyKeymint + AlwaysStrong/PIF + HMA 配置存档（脱敏公开版）。
- **[dm1016-rtd1195-android-optimization](https://github.com/Emilelu/dm1016-rtd1195-android-optimization)** — 大麦盒子 DM1016（Realtek RTD1195）Android 4.4 优化与逆向记录。
- **[k62-a31s-android-optimization](https://github.com/Emilelu/k62-a31s-android-optimization)** — 嘉视丽 K62（Allwinner A31s）Android 4.4.2 盒子优化：性能、ADB、root shell、Kodi 修复、系统精简。
- **[redmi-ax3000-immortalwrt-nss](https://github.com/Emilelu/redmi-ax3000-immortalwrt-nss)** — Redmi AX3000（RA81）刷 ImmortalWrt NSS 的完整记录与脱敏配置模板。
- **[mi-r3-lede-ci](https://github.com/Emilelu/mi-r3-lede-ci)** — 小米路由器 R3（MT7620A NAND）Lean LEDE 的 GitHub Actions 构建。

## DeepSeek Harness 与插件

- **[dsh-lean-seed](https://github.com/Emilelu/dsh-lean-seed)** — DSH 插件：恢复会话时裁剪旧轮次的 stream delta，降低 Host 堆内存占用。
- **[dsh-purge](https://github.com/Emilelu/dsh-purge)** *(fork 自 L1daye/dsh-purge)* — 以 1.17.1 为底座的 dsh 破甲融合版。
- **[awesome-dsh-plugin](https://github.com/Emilelu/awesome-dsh-plugin)** *(fork 自 awesome-dsh-plugin/awesome-dsh-plugin)* — DeepSeek Harness 插件精选列表。
- **[plugins](https://github.com/Emilelu/plugins)** *(fork 自 magpie-community/plugins)* — 社区维护的 OpenCode 编码套餐 provider 插件。
- **[magpie-plugin-xingchi](https://github.com/Emilelu/magpie-plugin-xingchi)** *(fork 自 2228293026/magpie-plugin-xingchi)* — Magpie 星驰插件：浏览器登录、多账号、自动签到、额度追踪、OpenAI Responses。
- **[raccoon-daily-claim](https://github.com/Emilelu/raccoon-daily-claim)** — 商汤小浣熊每日 300 积分自动领取：magpie 插件 + Playwright sidecar。
- **[wex-stale-group-cleanup](https://github.com/Emilelu/wex-stale-group-cleanup)** — 离线清理 WeXposed（微X模块 2.43）里失效的逐群红包配置。
- **[bili-toolkit](https://github.com/Emilelu/bili-toolkit)** *(fork 自 arisvia/bili-toolkit)* — B 站多账号多权益工具箱——漫游、软登出保活、大会员权益借用、4K / 杜比解锁。

## 创作

- **[murasaki-himawari-mv](https://github.com/Emilelu/murasaki-himawari-mv)** — 《紫色の向日葵》同人动画 MV 重制：66 镜，沿用原插画的苍白水彩风格。

## 其他

- **[netease-cloud-music](https://github.com/Emilelu/netease-cloud-music)** *(fork 自 chaunsin/netease-cloud-music)* — 网易云音乐 Golang 客户端；分支 `fix/fansgroup-remaining-upgrade-joined-groups`。

## 本仓库

- **[Emilelu](https://github.com/Emilelu/Emilelu)** — 这个个人主页仓库。

---

<sub>最近核对：2026-12-23。</sub>
