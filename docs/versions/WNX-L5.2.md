![FRAME WNX-L5.2 更新总览](https://raw.githubusercontent.com/Lyle-xub/FRAME-GR2/main/docs/assets/frame-wnx-l5.2-hero.png)

# FRAME · WNX-L5.2（历史版本）

<p align="center">
  <a href="https://github.com/Lyle-xub/FRAME-GR2/blob/main/docs/versions/WNX-L5.3.md"><img src="https://raw.githubusercontent.com/Lyle-xub/FRAME-GR2/main/docs/assets/version-wnx-l5.3.svg" alt="WNX-L5.3 · 当前版本" height="32"></a>
  <a href="https://github.com/Lyle-xub/FRAME-GR2/blob/main/docs/versions/WNX-L5.2.md"><img src="https://raw.githubusercontent.com/Lyle-xub/FRAME-GR2/main/docs/assets/version-wnx-l5.2.svg" alt="WNX-L5.2 · 历史版本" height="32"></a>
  <a href="https://github.com/Lyle-xub/FRAME-GR2/blob/main/docs/versions/WN3.md"><img src="https://raw.githubusercontent.com/Lyle-xub/FRAME-GR2/main/docs/assets/version-wn3.svg" alt="WN3 · 历史版本" height="32"></a>
</p>

**WNX-L5.2 固件 · FRAME 1.0.11（157）**。iOS 通过原 TestFlight 公测链接分发，可用版本以 TestFlight 为准。

## 下载

| 平台 | 下载 | 要求 |
| :-- | :-- | :-- |
| GR II固件 | [FRAME-GR2-WNX-L5.2-Firmware.zip](https://github.com/Lyle-xub/FRAME-GR2/releases/download/v1.0.10/FRAME-GR2-WNX-L5.2-Firmware.zip) | RICOH GR II |
| Android通用版 | [FRAME-Android-1.0.11-157.apk](https://github.com/Lyle-xub/FRAME-GR2/releases/download/v1.0.11/FRAME-Android-1.0.11-157.apk) | Android 8.0及以上 |
| Android ARM64 | [FRAME-Android-arm64-1.0.11-157.apk](https://github.com/Lyle-xub/FRAME-GR2/releases/download/v1.0.11/FRAME-Android-arm64-1.0.11-157.apk) | 可选较小安装包 |
| Mac · Apple Silicon | [FRAME-macOS-1.0.11-157-arm64.dmg](https://github.com/Lyle-xub/FRAME-GR2/releases/download/v1.0.11/FRAME-macOS-1.0.11-157-arm64.dmg) | macOS 13及以上 |
| Mac · Intel | [FRAME-macOS-1.0.11-157-x64.dmg](https://github.com/Lyle-xub/FRAME-GR2/releases/download/v1.0.11/FRAME-macOS-1.0.11-157-x64.dmg) | macOS 13及以上 |
| Windows安装版 | [FRAME-Windows-1.0.11-157-Setup.exe](https://github.com/Lyle-xub/FRAME-GR2/releases/download/v1.0.11/FRAME-Windows-1.0.11-157-Setup.exe) | Windows 10/11 x64 |
| Windows便携版 | [FRAME-Windows-x64-1.0.11-157.zip](https://github.com/Lyle-xub/FRAME-GR2/releases/download/v1.0.11/FRAME-Windows-x64-1.0.11-157.zip) | 完整解压后运行 |
| iPhone / iPad | [TestFlight公测](https://testflight.apple.com/join/UHu8JxZn) · 查看可用公测版本 | iOS / iPadOS 16及以上 |

[GitHub发行版](https://github.com/Lyle-xub/FRAME-GR2/releases/tag/v1.0.11) · [GitCode国内下载](https://gitcode.com/gcw_5N7kwGjx/FRAME-GR2/releases/v1.0.11) · [软件 SHA-256 校验](https://github.com/Lyle-xub/FRAME-GR2/releases/download/v1.0.11/SHA256SUMS.txt)

## WNX-L5.2 新增功能

- **Live Photo 拍摄与回放**：支持机身按键短按或长按拍摄照片与配套短片，回放中显示 Live 标记；新版 App 可独立发起拍摄，无需重新绑定按键。
- **电子管日期水印**：新增电子管风格的拍摄日期／时间，并优化样式选择和确认。
- **水印左右位置**：原有三槽自定水印增加各槽独立的左右位置调节。
- **GR II 相机外框**：更新相机背部外框素材及屏幕区域布局。
- **自定滤镜读回与调参**：新版 App 可读取当前自定滤镜的实际基础颜色及菜单参数，按 IMAGE 分组保存、读回参数，并确认机身滤镜切换结果。
- **实时取景状态**：向新版 App 提供画幅、自定义比例、裁切及 Shift 左右区域等读数，兼容原有状态读取方式。

- **Live 回放与 MY 拍摄改进**：左右键直接切换前后文件并减少切图等待；修复删除前方照片后切到 Live 的黑屏、MENU 退出及方向键锁住、多图视图误自动播放问题；MY1/MY2/MY3 可使用各自独立绑定的 Live 按键，并保留拍摄前的当前参数。
- **全照片格式 Live 拍摄**：RAW、RAW+JPEG 与 L/M/S/XS JPEG 均可用机身已绑定按键或 App 拍摄 Live；拍摄后恢复原格式及当前参数，支持各 MY 档位独立绑定。
- **原生日期／时间水印修复**：修复裁切画面中的数字和冒号字模错位，覆盖常用及自定义比例。

## FRAME 1.0.11 软件更新

- 加快相机连接，已识别的功能可先使用。
- 加快照片目录和缩略图加载，拍摄日期与 Live Photo 标记在后台补全。
- 优化 Live Photo 导出校验，避免误存为普通视频。
- 改善 iOS 滤镜拟合的稳定性，支持中断后恢复。
- 新增连接和照片加载耗时记录，方便排查问题。

## 安装与更新

GR II固件包内文件名为 `rg2_v003.frm`；首次安装FRAME前请确认相机已更新至理光官方3.00，并按包内使用说明操作。Mac按设备架构选择安装包；Windows可使用安装版或完整解压便携版。iOS通过TestFlight分发。

## 支持开发

如果 FRAME 让你的 GR II 多了一点想拍的理由，欢迎请我喝杯咖啡，支持后续开发与维护。

赞赏完全自愿。点一个 Star、分享你的作品或反馈使用体验，也同样是很好的支持。

<p align="center">
  <a href="https://github.com/Lyle-xub/FRAME-GR2/releases/download/v0.62.1-wn3/support-wechat.png">
    <img src="https://github.com/Lyle-xub/FRAME-GR2/releases/download/v0.62.1-wn3/support-wechat.png" alt="通过微信支付支持 FRAME 开发" width="300">
  </a>
  <a href="https://github.com/Lyle-xub/FRAME-GR2/releases/download/v0.62.1-wn3/support-alipay.png">
    <img src="https://github.com/Lyle-xub/FRAME-GR2/releases/download/v0.62.1-wn3/support-alipay.png" alt="通过支付宝支持 FRAME 开发" width="300">
  </a>
</p>
<p align="center"><sub>使用对应 App 扫码；也可点击图片保存后识别。感谢每一份支持。</sub></p>


## 其他版本

- [WNX-L5.3 与 FRAME 1.0.12（158）](https://github.com/Lyle-xub/FRAME-GR2/blob/main/docs/versions/WNX-L5.3.md)
- [WN3历史版本](https://github.com/Lyle-xub/FRAME-GR2/blob/main/docs/versions/WN3.md)

FRAME为独立扩展项目，不代表理光官方发布。胶片与相机商标归各自权利人所有。
