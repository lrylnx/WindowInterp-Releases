<div align="center">

<img src="docs/showcase/hero.webp" width="100%" alt="FrameGlide 帧流 · 为 Apple Silicon 打造的实时插帧工具，Build86 自建游戏实机截图" />

# FrameGlide 帧流

**让 Mac 的画面更流畅。**

专为 Apple Silicon 打造的实时帧生成工具。<br/>
游戏、电影、动画、普通窗口与采集卡预览，一套引擎，多种体验。

[![Download](https://img.shields.io/badge/下载最新版-macOS%20ARM64-1677FF?style=for-the-badge&logo=apple)](https://github.com/lrylnx/WindowInterp-Releases/releases/latest)
[![Version](https://img.shields.io/github/v/release/lrylnx/WindowInterp-Releases?style=for-the-badge&label=Latest)](https://github.com/lrylnx/WindowInterp-Releases/releases/latest)
[![macOS](https://img.shields.io/badge/macOS-15%2B-2B3445?style=for-the-badge&logo=apple&logoColor=white)](#安装与使用)

[**直接下载 2.3.2 · Build 99**](https://github.com/lrylnx/WindowInterp-Releases/releases/download/v2.3.2-B99/FrameGlide-Predict-2.3.2-B99-arm64.dmg)　·　[**观看 23 秒产品展示**](https://lrylnx.github.io/WindowInterp-Releases/showcase.html)　·　[完整使用指南](docs/history-and-guide.md)　·　[English / Other languages](docs/languages.md)

</div>

---

## 更高的流畅度，不必等下一次硬件升级

FrameGlide（原名 WindowInterp）通过运动估计生成中间画面，在合适的显示时序与负载下，将低帧率内容呈现得更连续。不是修改游戏引擎的原生渲染帧率，也不保证所有画面都零伪影。

<table>
<tr>
<td width="50%"><strong>游戏 · 低延迟</strong><br/>同步、极速、预测低延迟与预测稳帧，按跟手性和流畅度取舍。</td>
<td width="50%"><strong>视频 · 自动时序</strong><br/>针对片源帧率和屏幕刷新率安排生成帧，也支持固定倍率。</td>
</tr>
<tr>
<td><strong>本地视频直连</strong><br/>内置播放器直接解码，支持字幕、音轨、全屏和播放列表。</td>
<td><strong>游戏直连</strong><br/>接入的游戏可提供运动向量、深度或颜色纹理；未接入可授权窗口采集。</td>
</tr>
<tr>
<td><strong>一键窗口插帧</strong><br/>悬浮按钮、全局快捷键、菜单栏控制，不用反复切换主界面。</td>
<td><strong>原生 Metal 光流</strong><br/>Apple Silicon SIMD 优化，支持多档画质、分辨率及实验性 ANE 混合引擎。</td>
</tr>
</table>

## 为游戏而生，也为画面而生

<img src="docs/showcase/gaming.webp" width="100%" alt="Build86 实机飞行场景和同步呈现、极速模式、预测低延迟介绍" />

<table>
<tr>
<td width="50%"><a href="docs/showcase/flight-b86.webp"><img src="docs/showcase/flight-b86.webp" alt="Build86 30fps 飞行实机与性能 HUD" /></a><br/><strong>飞行 Demo</strong> · 30 FPS 输入</td>
<td width="50%"><a href="docs/showcase/circuit-b86.webp"><img src="docs/showcase/circuit-b86.webp" alt="Build86 高负载赛道实机与性能 HUD" /></a><br/><strong>赛道 Demo</strong> · 60 FPS 输入</td>
</tr>
</table>

以上为 M1 Max 的 Build86 自建测试场景截图，可点击查看原尺寸 HUD。实时 HUD 展示输入/实呈帧率、软件原帧延迟、GPU 耗时、负载、分辨率与帧间隔。游戏直连依赖游戏开发者接入，不向任意游戏注入代码，不承诺所有 CrossOver 或商业游戏均可直连。

## 看电影、动画，或任意受支持的窗口

<img src="docs/showcase/video-window.webp" width="100%" alt="窗口插帧深色界面和内置本地视频播放器" />

<table>
<tr><td width="50%"><img src="assets/2.0-main-light.png" alt="帧流浅色主界面" /><br/><strong>原生双栏主界面</strong> · 搜索、收藏与应用独立预设</td><td width="50%"><img src="assets/2.0-game-details.png" alt="游戏低延迟详细设置" /><br/><strong>详细设置</strong> · 画质、呈现、工作分辨率</td></tr>
<tr><td><img src="assets/2.0-hover-pill.png" alt="前台窗口悬浮插帧按钮" /><br/><strong>悬浮一键插帧</strong> · 不用切回主界面</td><td><img src="assets/2.0-settings-shortcuts.png" alt="可自定义全局快捷键" /><br/><strong>全局快捷键</strong> · 开始、停止、暂停和切换</td></tr>
</table>

界面示意使用早期 2.0 真实截图；新版设置或布局可能有所变化。内置播放器观看本地视频不需要录屏权限。

## 最新版本 · 2.3.2 Build 99

**看视频更同步。** 浏览器 FXFG 视频模式按实际画面延迟自动补偿音频，拖动进度、暂停恢复和换片后快速重校准。本地视频直连支持自动校准和手动 ±50ms 调整。

- M1 Max 内建 Retina 120Hz 测试中，注入延迟突变后，最后一次超过 5ms 误差的时间由约 13.99 秒降至 0.77 秒。
- 支持在菜单栏关闭窗口音画同步；首次使用可能需要系统音频权限。同一应用的其他标签页也可能受影响。
- 保留 Build 96 的光流与游戏时序策略；未承诺零伪影、零延迟或所有设备均可实现相同同步效果。

[Build 99 音画同步更新说明与实测](https://github.com/lrylnx/WindowInterp-Releases/releases/tag/v2.3.2-B99) · [Build 96 历史版本](https://github.com/lrylnx/WindowInterp-Releases/releases/tag/v2.3.2)

## 实测，而非仅仅展示 FPS

<img src="docs/showcase/performance.webp" width="100%" alt="Build86 M1 Max 实测，离屏 GPU 命令耗时 1.45 至 1.01 毫秒，飞行实呈 119.84 FPS，P99 8.33 毫秒" />

| Build 86 实测项目 | 结果 |
| :--- | ---: |
| 720p 飞行离屏 GPU 命令耗时中位数 | **1.45 → 1.01 ms** |
| 30 FPS 飞行 · 同步窗口 · 实呈帧率 | **119.84 FPS** |
| 同场景 P99 帧间隔 | **8.33 ms** |
| 14 个场景、224 张与 Build83 对齐生成帧 | **逐字节一致** |

M1 Max（24 核 GPU）、macOS 15.8.1、内建 Retina 120Hz。离屏 GPU 测试与窗口短测是两个测试；窗口测试存在 ToDesk 后台竞争负载。帧间隔、GPU 耗时与软件原帧年龄不等于真实鼠标到屏幕延迟。复杂遮挡、快速竖条、细线和姿态变化仍可能有伪影。

[历史 292 轮性能实测](https://lrylnx.github.io/WindowInterp-Releases/) · [画质与测试样张](https://lrylnx.github.io/WindowInterp-Releases/gallery.html) · [统计方法](https://lrylnx.github.io/WindowInterp-Releases/method.html) · [Build 99 最新发布说明](https://github.com/lrylnx/WindowInterp-Releases/releases/tag/v2.3.2-B99) · [2.3.1 历史发布说明](https://github.com/lrylnx/WindowInterp-Releases/releases/tag/v2.3.1)

## 23 秒认识 FrameGlide

<div align="center">
<a href="https://lrylnx.github.io/WindowInterp-Releases/showcase.html"><img src="docs/showcase/closing.webp" width="72%" alt="点击观看 FrameGlide 产品展示短片" /></a>
<br/>

[**▶ 在线播放产品展示短片**](https://lrylnx.github.io/WindowInterp-Releases/showcase.html) · [下载 MP4](docs/showcase/FrameGlide-Showcase.mp4)

</div>

短片由真实测试截图、历史 UI 和实测数据制作，为无声产品介绍动画，而非实际帧率或延迟的录像对照。

## 安装与使用

1. [下载最新版 DMG](https://github.com/lrylnx/WindowInterp-Releases/releases/latest)，核对 [SHA256](https://github.com/lrylnx/WindowInterp-Releases/releases/download/v2.3.2-B99/SHA256SUMS.txt)。
2. 退出旧版 FrameGlide 和独立播放器。将 DMG 中的应用拖入「应用程序」。
3. 打开 FrameGlide，选择窗口或本地视频。窗口采集需要授予系统屏幕与系统录音权限；本地视频直连无需录屏。
4. 可以通过鼠标悬浮胶囊，或者 `Control + Option + F` 快速对当前窗口开始插帧。

**系统要求：** Apple Silicon（M 系列），macOS 15 或更新版本。120Hz 体验需支持高刷新率的显示器。应用采用本地签名，未经 Apple 公证；如系统提示拦截，请在确认来源后通过「系统设置 → 隐私与安全性」的合法打开选项启动。

**推荐：** 首次使用选择默认纯 Metal。游戏先试同步/预测稳帧；优先跟手可尝试极速或预测低延迟。GPU 紧张时降低工作分辨率到 720p。实验性 ANE 默认关闭，尚未稳定超越优化纯 Metal。

## English

**FrameGlide** is a native real-time frame generation tool for Apple Silicon Macs (macOS 15+). It supports window interpolation, low-latency game modes, capture previews and direct local video playback. Build 99 adds fast audio-video recalibration for supported browser window playback, while retaining Build 96 Metal motion estimation and prediction timing; an optional ANE-assisted path is experimental. Results vary by content, hardware and display refresh, and artifacts remain possible. Direct game integration requires developer support.

[Download](https://github.com/lrylnx/WindowInterp-Releases/releases/latest) · [Showcase](https://lrylnx.github.io/WindowInterp-Releases/showcase.html) · [Benchmarks](https://lrylnx.github.io/WindowInterp-Releases/) · [Full guide](docs/history-and-guide.md)

---

<div align="center">

**FrameGlide 帧流** · Built for Apple Silicon

[版本记录](https://github.com/lrylnx/WindowInterp-Releases/releases)　·　[问题反馈 / Feedback](https://github.com/lrylnx/WindowInterp-Releases/issues)　·　[完整功能与历史版本](docs/history-and-guide.md)

</div>
