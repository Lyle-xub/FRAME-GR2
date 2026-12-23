# FRAME · WNX-L5.3 固件

<p align="center">
  <a href="https://github.com/Lyle-xub/FRAME-GR2/blob/main/docs/versions/WNX-L5.3.md"><img src="https://raw.githubusercontent.com/Lyle-xub/FRAME-GR2/main/docs/assets/version-wnx-l5.3.svg" alt="WNX-L5.3 · 当前版本" height="32"></a>
  <a href="https://github.com/Lyle-xub/FRAME-GR2/blob/main/docs/versions/WNX-L5.2.md"><img src="https://raw.githubusercontent.com/Lyle-xub/FRAME-GR2/main/docs/assets/version-wnx-l5.2.svg" alt="WNX-L5.2 · 历史版本" height="32"></a>
  <a href="https://github.com/Lyle-xub/FRAME-GR2/blob/main/docs/versions/WN3.md"><img src="https://raw.githubusercontent.com/Lyle-xub/FRAME-GR2/main/docs/assets/version-wn3.svg" alt="WN3 · 历史版本" height="32"></a>
</p>

**WNX-L5.3 固件 · FRAME 1.0.12（158）**。iOS 通过原 TestFlight 公测链接分发，可用版本以 TestFlight 为准。

## WNX-L5.3 固件更新

**12 月 23 日待办修订版**　已安装早期 WNX-L5.3 的用户请重新下载并手动更新固件。无需更新 App 或重新同步页面。

- 待办摘要和完整清单都支持右键循环选择任务。选中项会自动滚动到可见区域，上下键仍可浏览滤镜。
- 按 OK 标记完成，再按一次即可恢复。即使全部完成，也能逐条恢复。
- 保留英文和繁体中文开机黑屏、简体中文快捷键乱码的修复。
- 在「版本信息」按右键进入全屏仪表盘，按上下键浏览滤镜、DISP 翻页、左键退出。
- 页面保存在机身内部，断开手机、取出 SD 卡或重启后仍可显示。
- 新增功能的界面文字跟随机身语言，支持简体中文、英文和繁体中文。

## 下载

| 平台 | 下载 | 要求 |
| :-- | :-- | :-- |
| GR II固件 | [FRAME-GR2-WNX-L5.3-Firmware.zip](https://github.com/Lyle-xub/FRAME-GR2/releases/download/v1.0.12/FRAME-GR2-WNX-L5.3-Firmware.zip) · [原始固件](https://github.com/Lyle-xub/FRAME-GR2/releases/download/v1.0.12/rg2_v003.frm) | RICOH GR II |
| Android通用版 | [FRAME-Android-1.0.12-158.apk](https://github.com/Lyle-xub/FRAME-GR2/releases/download/v1.0.12/FRAME-Android-1.0.12-158.apk) | Android 8.0及以上 |
| Android ARM64 | [FRAME-Android-arm64-1.0.12-158.apk](https://github.com/Lyle-xub/FRAME-GR2/releases/download/v1.0.12/FRAME-Android-arm64-1.0.12-158.apk) | 可选较小安装包 |
| Mac · Apple Silicon | [FRAME-macOS-1.0.12-158-arm64.dmg](https://github.com/Lyle-xub/FRAME-GR2/releases/download/v1.0.12/FRAME-macOS-1.0.12-158-arm64.dmg) | macOS 13及以上 |
| Mac · Intel | [FRAME-macOS-1.0.12-158-x64.dmg](https://github.com/Lyle-xub/FRAME-GR2/releases/download/v1.0.12/FRAME-macOS-1.0.12-158-x64.dmg) | macOS 13及以上 |
| Windows安装版 | [FRAME-Windows-1.0.12-158-Setup.exe](https://github.com/Lyle-xub/FRAME-GR2/releases/download/v1.0.12/FRAME-Windows-1.0.12-158-Setup.exe) | Windows 10/11 x64 |
| Windows便携版 | [FRAME-Windows-x64-1.0.12-158.zip](https://github.com/Lyle-xub/FRAME-GR2/releases/download/v1.0.12/FRAME-Windows-x64-1.0.12-158.zip) | 完整解压后运行 |
| iPhone / iPad | [TestFlight公测](https://testflight.apple.com/join/UHu8JxZn) · 查看可用公测版本 | iOS / iPadOS 16及以上 |

[GitHub发行版](https://github.com/Lyle-xub/FRAME-GR2/releases/tag/v1.0.12) · [GitCode国内下载](https://gitcode.com/gcw_5N7kwGjx/FRAME-GR2/releases/v1.0.12) · [文件 SHA-256 校验](https://github.com/Lyle-xub/FRAME-GR2/releases/download/v1.0.12/SHA256SUMS.txt)

## WNX 相对 WN3 的新增功能

### 🎞️ 色彩与参数

- **高光溢出与横向拉丝**：配合原生、负片和自定滤镜，在颜色处理后叠加；HDF 与颗粒可分别调整。
- **原生拟合 / LUT17**：自定滤镜按 DISP 切换，底栏显示当前方式，OK 确认选用。
- **V5 联合拟合**：导入 CUBE / XMP 时可选择 WN3 原拟合或 V5，支持暂停、继续与恢复。
- **更多参数入口**：「无」、负片与自定滤镜有独立参数页；原生滤镜保留原生数值刻度与调整习惯。
- **预设与参考图**：内置 CINESTILL 800T，多场景参考图支持左右切换，也可使用自己的照片。

### 🖼️ 构图与照片信息

- **更多画幅**：XPan、自定义比例及独立 RAW 比例设置。
- **三槽自定水印**：App 可导入、预览与调整，并可选择 GR 标识和照片装饰。
- **原生 DISP 面板**：回放时查看拍摄当时的滤镜名称、图标与参数。
- **RAW 编辑扩展**：支持负片、自定滤镜及 HDF、颗粒与两项光效参数。

### 🔊 音效与关机素材

- **音效编辑**：导入、试听和裁剪关机音效、快门提示音与对焦确认音。
- **关机图片与动画**：预览、缩放、旋转、调整构图，并分别管理画面和声音。

### 📲 App 与传输

- **旧固件兼容**：基础连接和原图导出不依赖新扩展接口；各功能按实际固件能力开放。
- **原始 JPEG / DNG**：按日期浏览并导出原文件，保留原始字节。
- **SD 文件与固件上传**：支持中文等 Unicode 文件名、连续分片、取消和保存结果核对。
- **多平台**：Android、Apple Silicon Mac、Intel Mac、Windows、iPhone / iPad 使用一致的功能分组。
- **统一反馈**：浮层进度与结果提示，减少旧连接和后台任务对新操作的干扰。

## 安装与使用

安装固件后，在机身「版本信息」按右键进入仪表盘。连接相机 Wi-Fi，在 FRAME 的「相机 → 页面编辑」中选择模板，点「确认添加」后继续编辑，点「同步」写入机身。

本固件仅适用于 RICOH GR II。首次安装前请按理光官方说明确认机身已更新至官方 3.00，升级文件保留原名 `rg2_v003.frm`。这是非官方固件，待办按键和开机修复均已通过实机测试。升级前请备份照片并充满电，升级过程中切勿断电或取卡。

Mac 按芯片架构选择安装包。Windows 可直接运行安装版，或完整解压便携版后运行 `FRAME.exe`。iOS 请通过 TestFlight 查看可用构建。

[图文更新教程](https://github.com/Lyle-xub/FRAME-GR2/blob/main/docs/versions/WN3.md#正常更新教程)
