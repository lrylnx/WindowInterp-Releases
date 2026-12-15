# WindowInterp for macOS · 窗口插帧助手

**Frame interpolation for macOS windows and local videos.** WindowInterp generates intermediate frames to make motion smoother on Apple Silicon Macs. It includes a refresh-synced LSFG mode, an Apple-native option, and a standalone local video player.

**macOS 窗口插帧与本地视频补帧。** 选中窗口即可开启插帧，覆盖层允许鼠标和键盘继续操作源应用。内置播放器可直接处理本地视频的解码帧。

[Download the latest release · 下载最新版](https://github.com/lrylnx/WindowInterp-Releases/releases/latest)

简体中文 · English · [日本語](docs/languages.md#日本語) · [한국어](docs/languages.md#한국어) · [Español](docs/languages.md#español) · [Français](docs/languages.md#français) · [Deutsch](docs/languages.md#deutsch) · [Português](docs/languages.md#português) · [Русский](docs/languages.md#русский) · [Italiano](docs/languages.md#italiano)

![WindowInterp window interpolation controls](assets/window-interpolation.webp)

## Features

- **Window frame interpolation.** Select a window and click **Start**. A click-through overlay follows the source while it moves or resizes.
- **Local video frame interpolation.** Open a file in the controller. The player includes seeking, full screen, single-file repeat, folder playback and an optional brightness boost.
- **Refresh synchronization and cadence detection.** WindowInterp estimates source cadence from changes in the captured picture and schedules frames against the display refresh. Seeking and variable-frame-rate playback use media timestamps in the local player.
- **Quality and performance controls.** Choose native processing resolution or the 960p balanced mode for captured windows. The optional HUD reports real presentation FPS, frame gaps, dropped frames and GPU work.
- **English and Simplified Chinese interface.** The app follows the language macOS selects for it. This release translates the main controls and player. Some diagnostics and less-used messages are still in Chinese.

![WindowInterp playing an animated demo in its local video player](assets/video-player.webp)

## Install and use

1. Download and unzip the release. Move the app to **Applications**.
2. Open the app. The release is locally signed. The release has not been notarized by Apple.
3. Grant **Screen Recording** permission when macOS requests it for window capture.
4. Select a window and click **Start**, or click **Open Video** for a local file.

Requires **Apple Silicon and macOS 15 or later**. Playback smoothness depends on the source cadence, display, resolution and GPU load. Protected video may be unavailable for capture. Short tests cover 50, 60, 75, 100 and 120 Hz. Higher rates were checked in timing simulations. Moving a window across displays can briefly interrupt presentation.

## 功能

- **窗口插帧**支持目标窗口跟随，可在移动或调整大小时跟随源窗口。
- **本地视频直连**支持进度跳转、全屏、单片循环和同目录连播。
- **显示刷新同步**会估算源节奏并根据显示时点调度。支持 LSFG 和系统与硬件兼容时的苹果原生插帧。
- **性能统计**可查看实际呈现帧率、长帧、丢帧和 GPU 开销。窗口模式提供原始分辨率和 960p 平衡档。
- **界面语言**跟随 macOS 的应用语言。主要界面支持简体中文和英文，部分诊断仍为中文。

需 Apple Silicon 和 macOS 15 或更新版本。下载并解压后将 App 放进「应用程序」。使用窗口插帧时，按系统提示授予屏幕录制权限。成品为本地签名，尚未完成 Apple 公证。

[查看简体中文界面截图](assets/controller-zh.webp)

[发布记录](https://github.com/lrylnx/WindowInterp-Releases/releases) · [问题反馈](https://github.com/lrylnx/WindowInterp-Releases/issues)
