# Moonlight Android · BraviaFix

> **非官方兼容性分支**：专注修复**国行索尼 BRAVIA 电视在 Moonlight / Sunshine 投屏、串流时黑屏**的问题。修复版 APK 见 [Releases](https://github.com/zeroooi/moonlight-android-braviafix/releases)。

## 问题与已实测设备

在国行 **Sony BRAVIA K-85XR70（BRAVIA 4K AE2）** 上，原版 Moonlight 可以连接主机，但串流画面黑屏。电视配置为 Android 14（API 34），只有 32 位 `armeabi-v7a` 环境，Mali-G57 GPU，4K 面板，Wi-Fi 6（5 GHz）。

- 已观察到的现象：普通 H.264/HEVC 串流黑屏、光标可见；logcat 中 `c2.mtk.avc.decoder` / `c2.mtk.hevc.decoder` 反复重建，并出现 `DroppedReset`、`Video overflow`。同类黑屏也出现在部分依赖 MediaCodec 直接输出的第三方投屏/串流应用上。
- 已确认硬件解码能力正常：同一台电视用 MX Player 普通播放 HEVC 文件时，`c2.mtk.hevc.decoder` 可以正常出画。

## 核心问题与修复思路

这是一次由开源 AirPlay 接收端 [uxplay-android](https://github.com/gzhanlei/uxplay-android) 启发的 MediaCodec 配置兼容性修复。

1. 原版 Moonlight 在收到 SPS/PPS 之前就创建并启动 `MediaCodec`，之后把参数集作为 `BUFFER_FLAG_CODEC_CONFIG` 输入缓冲提交；初始化时还会尝试 Android `low-latency`、MTK `vdec-lowlatency`、实时优先级等厂商扩展参数。
2. uxplay-android 的 `VideoSink` 在同一台电视上可以正常显示。它不使用上述低延迟 hints，而是在收齐 VPS/SPS/PPS 后重建 decoder，并把 CSD 直接写入 `MediaFormat` 再 `configure()`：H.264 使用 `csd-0`/`csd-1`，HEVC 将 VPS/SPS/PPS 按顺序合并到 `csd-0`。
3. **BraviaFix** 将该配置思路移植到 `MediaCodecDecoderRenderer`：默认启用 Sony/MTK 兼容模式，跳过 vendor low-latency/priority hints；在参数集到齐后通过现有线程静默屏障重建解码器，以 configure-time CSD 重新配置，并在参数集变化时安全重配。原有渲染、输入、分辨率切换与 Surface 路径保持不变。

需要 A/B 对照时，可加 `-PsonyBraviaDecoderCompat=false` 构建关闭兼容模式的版本。完整的源码对照、修改清单与日志定位见 [技术记录](docs/sony-bravia-uxplay-decoder-compat.md)。

## 下载与实测状态

- **已实测成功**：Sony BRAVIA K-85XR70（国行 BRAVIA 4K AE2，Android 14，32 位 `armeabi-v7a`）。修复构建连接 PC 后已成功显示串流画面，不再黑屏。
- 安装包见 [Releases](https://github.com/zeroooi/moonlight-android-braviafix/releases)，为 `nonRoot debug`、仅 `armeabi-v7a` 的侧载 APK（`com.limelight.debug`，可与商店版共存），由 GitHub Actions 构建并验证。
- 安装命令：`adb install -r moonlight-android-braviafix-*.apk`。
- 目前只在上述型号上实测，其他索尼型号、固件或其他厂商设备尚未验证；这是社区实验性修复，不是 Moonlight 官方发布。

---

## Upstream Moonlight Android

[![CI](https://github.com/moonlight-stream/moonlight-android/actions/workflows/ci.yml/badge.svg)](https://github.com/moonlight-stream/moonlight-android/actions/workflows/ci.yml)
[![Translation Status](https://hosted.weblate.org/widgets/moonlight/-/moonlight-android/svg-badge.svg)](https://hosted.weblate.org/projects/moonlight/moonlight-android/)

[Moonlight for Android](https://moonlight-stream.org) is an open source client for NVIDIA GameStream and [Sunshine](https://github.com/LizardByte/Sunshine).

Moonlight for Android will allow you to stream your full collection of games from your Windows PC to your Android device,
whether in your own home or over the internet.

Moonlight also has a [PC client](https://github.com/moonlight-stream/moonlight-qt) and [iOS/tvOS client](https://github.com/moonlight-stream/moonlight-ios).

You can follow development on our [Discord server](https://moonlight-stream.org/discord) and help translate Moonlight into your language on [Weblate](https://hosted.weblate.org/projects/moonlight/moonlight-android/).

### Downloads
* [Google Play Store](https://play.google.com/store/apps/details?id=com.limelight)
* [Amazon App Store](https://www.amazon.com/gp/product/B00JK4MFN2)
* [F-Droid](https://f-droid.org/packages/com.limelight)
* [APK](https://github.com/moonlight-stream/moonlight-android/releases)

### Building
* Install Android Studio and the Android NDK
* Run ‘git submodule update --init --recursive’ from within moonlight-android/
* In moonlight-android/, create a file called ‘local.properties’. Add an ‘ndk.dir=’ property to the local.properties file and set it equal to your NDK directory.
* Build the APK using Android Studio or gradle (prebuilt native dependencies are downloaded automatically by Gradle during the build)

### Authors

* [Cameron Gutman](https://github.com/cgutman)  
* [Diego Waxemberg](https://github.com/dwaxemberg)  
* [Aaron Neyer](https://github.com/Aaronneyer)  
* [Andrew Hennessy](https://github.com/yetanothername)

Moonlight is the work of students at [Case Western](http://case.edu) and was
started as a project at [MHacks](http://mhacks.org).
