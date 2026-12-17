# PixelOS 16 GSI (Beryl Packed)

> **Authors / 署名**：**GCAlphaMC** & **Antigravity**

基于 Android 16 PixelOS GSI（System-as-Root, `ext4`）的实机完整打包系统镜像，已将当前生效的全部 KernelSU Overlay 模块、完整 Google 全家桶以及针对 `beryl`（Redmi Note 14 5G / `24094RAD4C`）的本地化与界面 RRO 适配模块直接整合进 `system` 镜像中，开箱即用。

---

## 基本信息

| 项目 | 说明 |
| --- | --- |
| **基础系统** | PixelOS GSI — Android 16 (`BP4A.251205.006`) |
| **适配与打包设备** | `beryl` (`24094RAD4C`) |
| **分区格式** | System-as-Root (`ext4` 原始镜像，Volume Name `/`，已移除 `shared_blocks`，支持读写挂载) |
| **解压后镜像大小** | 约 `5.5 GB`（预留 ~33 MB 空闲空间与 6143 个空闲 inode） |
| **发布格式** | `zstd` 压缩 + `1800 MB` 分卷（适应 GitHub Releases 单文件 2 GB 限制） |
| **制作与署名** | **GCAlphaMC** & **Antigravity** |

---

## 为什么体积较大（~5.5 GB）？

本镜像为**未压缩的 `ext4` 原始镜像**，并且直接内置了完整的 Google 应用套件与多项适配修复模块，因此体积大于精简版 GSI：

- **原始 `system_a` 基础系统**：`~3.2 GB`
- **`pixel_gapps_systemizer`（完整 Google 全家桶）**：`+2.0 GB`
  - 包含 Photos、YouTube、PixelCameraServices、Gmail、Gboard、Maps、Docs、Recorder、Google Home、YouTube Music、Calendar、Calculator、Drive 等
- **`codex_google_system_app`（Google App）**：`+334 MB`
  - 包含 `GoogleQuickSearchBox`
- **内置 RRO 适配与界面修复模块**：`~30 MB`
  - `pixelos_zhcn_rro`（系统中文翻译增强 RRO，v1.0.2）
  - `cn_carrier_ims_rro`（国内运营商 IMS 配置 RRO）
  - `gsi_adapter_rro`（GSI 适配 RRO）
  - `beryl_lock_icon_pixel_pitch`（锁屏图标像素间距适配）
  - `small_clock_layout_fix`（锁屏小时间布局修复）
  - `suw_back_fix_rro`（修复 `glif_expressive` 设置向导中 Pixel 启动器 Taskbar 返回键错位至右下角偏上的问题）
  - `hotword_enrollment_riscv`（MediaTek VoW 硬件语音唤醒 `HotwordEnrollmentOKGoogleRISCV` / `XGoogleRISCV` 及依赖）
  - `WorkSettingPro`

打包过程基于底层 `/dev/block/mapper/system_a` 克隆并同步 5 个生效的 overlay 目录，完整保留 `/` 根目录结构、符号链接、挂载点权限及所有文件的精确 SELinux Context，未混入运行时 `tmpfs` 覆盖项，并通过 `e2fsck` 完整性校验。

---

## 下载、合并与解压

前往 [Releases](https://github.com/GCAlphaMC/PixelOS-16-GSI-Beryl-Packed/releases) 页面下载全部 `system_packed.img.zst.part*` 分卷文件以及 `SHA256SUMS.txt` 至同一目录。

### Linux / macOS / Termux

```bash
# 1. 合并分卷
cat system_packed.img.zst.part* > system_packed.img.zst

# 2. 校验完整性（可选但强烈建议）
sha256sum -c --ignore-missing SHA256SUMS.txt

# 3. 使用 zstd 解压得到 system_packed.img
zstd -d system_packed.img.zst
```

### Windows（PowerShell / CMD）

```cmd
:: 1. CMD 合并分卷
copy /b system_packed.img.zst.part* system_packed.img.zst
```

```powershell
# 2. 校验 SHA256（与 SHA256SUMS.txt 中 system_packed.img.zst 对应）
Get-FileHash .\system_packed.img.zst -Algorithm SHA256

# 3. 解压（可使用 7-Zip-zstd / NanaZip / zstd CLI）
zstd -d system_packed.img.zst
```

---

## 刷入指南（fastbootd）

> ⚠️ **重要提醒**
> - 解压后的 `system_packed.img` 约 **5.5 GB**。刷入动态分区（`super`）前，请确保设备 `super` 分区剩余容量足够；若提示空间不足，可能需要先在 `fastbootd` 中删除不需要的逻辑分区（例如 `product_a` 等，具体视机型分区表而定）。
> - 刷机有风险，操作前请务必备份重要数据与原分区镜像。

```bash
# 进入 fastbootd
adb reboot fastboot

# 刷入 system 镜像
fastboot flash system system_packed.img

# 首次刷入或跨包切换建议清除数据（会清空用户数据！）
# fastboot -w

# 重启设备
fastboot reboot
```

---

## 免责声明

本镜像仅供学习、测试与个人备份交流使用，请自行评估刷机风险并做好数据备份。

---

*Built, packed & published by **GCAlphaMC** & **Antigravity**.*
