# FrameGlide Predict 帧流 2.3.1 · Metal 引擎优化

<img src="../assets/icon-2.0.png" width="88" alt="FrameGlide" align="left" />

**FrameGlide（原名 WindowInterp）** 为 Apple Silicon Mac 的游戏窗口、播放器窗口、采集卡预览和本地视频生成中间帧。支持 macOS 15 及以上，提供简体中文和英文界面。

[**下载 arm64 DMG**](https://github.com/lrylnx/WindowInterp-Releases/releases/download/v2.3.1/FrameGlide-Predict-2.3.1-B86-arm64.dmg)　·　[发布说明与校验值](https://github.com/lrylnx/WindowInterp-Releases/releases/tag/v2.3.1)　·　[**历史性能实测**](https://lrylnx.github.io/WindowInterp-Releases/)　·　[2.0.14 试炼场与测试片](https://github.com/lrylnx/WindowInterp-Releases/releases/download/v2.0.14/FrameGlide-TestKit-2.0.14.zip)

<br clear="left" />

## 2.3.1 · Build 86 Metal 引擎优化

- 默认纯 Metal：Apple Silicon SIMD 并行粗搜索和次粗搜索，保持原算法的精确候选及精修。14 个场景 224 张对齐生成帧与 Build83 逐字节一致。
- M1 Max 同输入 720p 离屏飞行场景 GPU 命令耗时中位约 1.45 → 1.01 ms；重载实机同算法基线中约 2.53 → 2.32 ms。数据不代表每种场景均有相同比例的提升。
- 可选「设置 → 通用 → 实验性 ANE 光流」，默认关闭，下次启动插帧生效。混合路径尚未稳定超越优化纯 Metal，不建议默认启用。
- 原有模式、中文性能 HUD、本地视频直连和游戏直连功能保持。复杂遮挡或快速竖条等画质问题仍未完全解决。

[2.3.1 发布说明](https://github.com/lrylnx/WindowInterp-Releases/releases/tag/v2.3.1) · [SHA256 校验](https://github.com/lrylnx/WindowInterp-Releases/releases/download/v2.3.1/SHA256SUMS.txt)

## 2.2.8 · Build 83 中文性能 HUD

新的窗口性能 HUD 采用左上角深色半透明横条，显示插帧模式、输入 / 实呈帧率、原帧采集至呈现延迟、GPU 耗时、整机 GPU / CPU 负载、工作与输出分辨率、刷新率及帧间隔 P95。指标每秒更新，窄窗口自动折行；可在设置或菜单栏的「常驻性能 HUD」开关控制。

**M1 Max 内建 Retina 120 Hz 实机截图（720p 工作分辨率，3072×1728 输出）：**

![FrameGlide 中文 HUD · 30→120 FPS](../assets/hud-2.2.8-30to120.png)

![FrameGlide 中文 HUD · 60→120 FPS](../assets/hud-2.2.8-60to120.png)

- 30/60 fps 飞行 Demo 切换、HUD 实时关闭与重新开启，以及从主程序启动窗口插帧均通过短时验收。
- 本次只更新 HUD / 统计界面，保留 Build82 的光流模型、方向修复与引擎路径。
- 原帧延迟为软件采集到呈现时间，不是鼠标到屏幕的端到端延迟；GPU 耗时为现有引擎处理统计。截图为测试时刻的真实数值，不代表所有游戏性能。

## 2.2.7 · Build 82 窗口方向修复

- 修复原生尺寸 SDR 窗口插帧在部分场景中出现的上下颠倒。校正 Metal 原生显示拷贝的垂直方向，不更换光流模型、不新增独立增强模式。
- M1 Max 内建 Retina 120 Hz：8 种模式的 101 张方向取样全部正向；3 个非对称真实视频中 118 张明确正向、0 张明确倒置、6 张不确定。原生快速路径仍正常工作。
- 窗口短测呈现：对话片 119.78 FPS、车辆追逐 119.89 FPS、动画 118.04 FPS（P95 帧间隔均约 8.33 ms）。本地直连独立验证方向正常。短测不代表所有机型、全部片源、全场景画质或长期性能。

## 2.2.6 · Build 81 通用光流更新

- 在 FXFG 基础上引入训练式候选位移排序、运动边界及双向一致性修正，提升大位移和部分高速缩放场景的连续性。
- 标准、平衡档的窗口插帧与本地 SDR 视频直连自动启用；无需单独的视频增强模式。性能档、低延迟游戏、预测、HDR 路径保持原有光流。
- 本地验收版在 480 个独立合成测试场景的可见区域位移误差由 32.21 降至 24.35 px（降低约 24.4%）。37,690 组真实中间帧对照的轮廓亮度误差下降约 1%，细边错配率略升；高速缩放竖条断裂明显减少，但位置偏差、残影和动画细线变形仍可能存在。
- M1 Max 内建 Retina 120 Hz 本地验收版短测：六段视频直连 118.33–120.00 FPS，通用窗口 119.61 FPS，P95 帧间隔约 8.33 ms。相比 Build80，新光流更消耗 GPU；个别片段仍有约 25 ms 长帧。不代表所有场景或机型均达到该表现。正式预编译 DMG 复验：4K 关键八帧与验收版逐字节一致，内屏短测实际呈现 119.70 FPS。

### 历史 2.2.5 通用光流更新

在 FXFG 开源光流基础上重新训练周期纹理运动校正，减少百叶窗、栏杆等重复横竖线错误匹配引起的亮斑和形变。新校正已经融入普通 FXFG，无需选择专门的视频增强模式。

- **窗口插帧和手动窗口倍率**：标准、平衡档自动使用新光流。
- **本地 SDR 视频直连**：标准、平衡档自动使用同一光流。
- **性能档、游戏低延迟/预测、游戏直连、HDR 本地视频**：沿用原有路径。
- **更省电**为 720p 平衡档；更平稳为 960p 平衡档；更清晰为原始分辨率标准档。

独立合成运动真值测试（1,767,556 个有效双向光流位置）总体平均误差由 2.3313px 降至 2.1047px；91,838 个有校正候选的位置由 8.3839px 降至 4.0228px。不是所有画面的伪影改善比例。真实片源抽样中重复横线破碎明显改善；突变姿态、快速遮挡仍可能产生局部伪影。未加入主动整帧回退，不宣称全场景无变形。

## 游戏直连

在主界面或菜单栏打开「游戏直连…」，选「启动示例 · 棱镜工厂」即可试用。游戏在自己的 Metal 窗口中呈现原帧和生成帧，控制面板显示当前路径与帧数。

- **A 级** 使用游戏提供的颜色、运动向量和深度。
- **B 级** 在缺少可靠运动或深度数据时，直接使用游戏颜色纹理预测补帧。
- **C 级** 未接入的游戏可由用户明确允许回退到普通窗口采集，需要系统录屏授权。

A、B 需要游戏开发者主动集成，无需屏幕录制权限。帧流不会向任意游戏注入代码。游戏沿用原有低延迟及预测算法，此次更新不改变游戏路径。公开版面向 Apple Silicon Mac，包含原生示例，不含 Windows 实验开发组件。

## 历史 2.2.2 实测范围

在 M1 Max 上，用 3840 × 2160、24 fps 的 SDR 测试文件进行窗口播放。标准和平衡两档都以 3840 × 2160 解码并运行训练光流。测试片由较小的百叶窗样片放大生成，用于验证尺寸和引擎选择。实际播放窗口小于 4K，未测全屏 4K 持续帧率。

Chrome 窗口也已验证新模型参与合成。内屏 60 Hz 下，两个 720p 游戏示例的 A、B 路径短测分别约为 60.0 和 59.7 fps，原帧确认率均为 100%。这组结果仅适用于随附示例。

## 安装与使用

退出旧版和独立播放器。打开 DMG，把 FrameGlide Predict.app 拖入「应用程序」后启动。应用采用本地临时签名，未经 Apple 公证。请先核对来源和 [SHA-256](https://github.com/lrylnx/WindowInterp-Releases/releases/download/v2.3.1/SHA256SUMS.txt)。如系统拦截，请使用「系统设置 → 隐私与安全性」提供的打开选项。窗口捕获无画面时检查「屏幕与系统录音」权限后重启应用。

- **60 Hz 游戏**　先试 30 fps 源、预测稳帧、900p。GPU 紧张时试 720p。
- **120 Hz 游戏**　优先帧间均匀可选稳帧。低延迟模式等待较短，可能出现撕裂或长短帧交替。
- **影片**　优先本地直连。24 fps 播放器窗口在 60 Hz 下手动 2× 目标 48 fps，3× 上限为 60 fps。

## 历史测试 · 2.0.14 · Apple M1 Max 性能实测 · 60 Hz 与 120 Hz

2026-12-30，M1 Max 24 核 GPU、64 GB、macOS 15.8.1，内建 3456 × 2234 屏幕。游戏通常输出 3072 × 1730，直连输出 2560 × 1440。外接 144 Hz 主屏和后台程序保持运行。Air、Max 是同机运行的两个旧软件版本。使用自建游戏和无声影片，未在 M4 Air 或外接屏上验证合并版。

**2.0.14 公开 DMG** 使用预编译的 Metal 及 Core Image 库。内屏 60 Hz 抽测各一次，24 fps 湖面手动 2×、3× 分别实呈 **48.09、60.00 fps**，30 fps 公路低延迟、稳帧分别为 **59.82、60.00 fps**。[四轮完整记录](https://lrylnx.github.io/WindowInterp-Releases/table-distribution-checks.html) · [72 组离屏画质复核](https://lrylnx.github.io/WindowInterp-Releases/table-distribution-quality.html)

**原测试版** 共 256 轮主测和 36 轮追加，三版合计 361,173 帧。2.0.14 占 184 轮。下表为同一场景各版三轮中位数，每秒原帧按总量计算。公开包未重跑整套测试。

| 内屏与场景 | Air 2.0.13 | Max 2.0.12 | Predict 2.0.14 |
|---|---:|---:|---:|
| 60 Hz · 40 fps 靶场低延迟，实呈 fps | 51.02 | 57.79 | **59.09** |
| 60 Hz · 24 fps 湖面手动 3×，原帧数/秒 | 11.99 | 24.01 | **24.03** |
| 120 Hz · 60 fps 轨道稳帧，实呈 fps | 116.57 | 116.71 | **119.59** |
| 同上，帧间隔 P99 ms | 16.67 | 16.67 | **8.33** |
| 同上，原帧等待 P95 ms | 29.58 | 29.93 | **36.80** |

稳帧改善了轨道场景的间隔，原帧等待也更长。四个游戏共匹配 940 个模拟操作，120 Hz 低延迟和稳帧的操作 P95 分别为 39.03 和 57.81 ms。没有测量真实键鼠或面板发光。120 Hz 五段本地影片直连各一轮实呈 119.03–119.76 fps，三轮湖面对照中位数为 118.87 fps。

[全部 292 轮](https://lrylnx.github.io/WindowInterp-Releases/runs.html) · [全部数据表](https://lrylnx.github.io/WindowInterp-Releases/catalog.html) · [画质与样张](https://lrylnx.github.io/WindowInterp-Releases/gallery.html) · [回归记录](https://lrylnx.github.io/WindowInterp-Releases/checks.html) · [统计方法](https://lrylnx.github.io/WindowInterp-Releases/method.html) · [离线交互报告](https://github.com/lrylnx/WindowInterp-Releases/releases/download/v2.0.14/FrameGlide-Report-2.0.14.html)

**Machine-readable benchmarks**　[CSV · 292 runs × 66 fields](data/runs-292.csv) · [JSON · English keys](https://lrylnx.github.io/WindowInterp-Releases/data/benchmarks.json) · [Data catalog](https://lrylnx.github.io/WindowInterp-Releases/data/catalog.json) · [Raw traces](https://github.com/lrylnx/WindowInterp-Releases/releases/download/v2.0.14/FrameGlide-Measurements-2.0.14.zip)

**Apple Silicon frame interpolation benchmark**　On the built-in M1 Max 120 Hz display, FrameGlide Predict 2.0.14 reached 119.59 presented fps from a 60 fps synthetic orbit scene in steady mode. P99 frame interval was 8.33 ms and P95 original-frame age was 36.80 ms. These are medians of three original test runs. Separate 60 Hz checks are provided for the precompiled download.

[历史发布记录](https://github.com/lrylnx/WindowInterp-Releases/releases) · [问题反馈](https://github.com/lrylnx/WindowInterp-Releases/issues) · [其他语言简介](languages.md)

---

以下为 2.0 版界面和功能介绍，当前下载与测试结果见上方。

## 一、全新品牌与图标

- **新名字与新图标**：中文名「**帧流**」，英文 **FrameGlide**；图标从早期的「播放器三角 + 固定 ×12 角标」换成全新的「**宝石蓝叠窗**」——三扇磨砂玻璃窗口由远及近递进，直接表达窗口与画面帧的流转，不再把倍率写死在图标上。
- **全尺寸重制**：主程序与内置视频播放器（帧流播放器）统一使用新图标，按 macOS 标准 `824×824`（1024 画布四边留白 100px）网格与连续曲率圆角裁切，内置 16px–1024px 全尺寸图层。
- **清爽的主界面配色**：左栏选中项改为浅蓝渐变圆角卡片与左侧指示条，浅色外观下选中文字固定深墨蓝墨色（窗口获焦不会被系统刷成纯白字），深色外观自动切换高对比亮字。

---

## 二、悬浮一键插帧（2.0 新功能）

鼠标移到**当前前台焦点窗口**上，窗口右上角内侧会自动浮出一颗蓝色「⚡插帧」小胶囊；点一下就直接给这个窗口开插帧，**不会切换前台焦点，也不用先切回主界面**。

<img src="../assets/2.0-hover-pill.png" width="880" alt="悬浮一键插帧胶囊实机效果" />

- **点击直达插帧**：胶囊属于非激活浮动面板且支持首击响应，点它时焦点仍留在你的游戏或应用窗口里，不抢键盘鼠标输入。
- **跟手又不打扰的显隐规则**：
  - 鼠标停在胶囊上不会自动收起，可以放心移过去点击；
  - 鼠标按下瞬间立即隐藏，避免挡操作；
  - 移开窗口后保留 **2.5 秒宽限期**，刚移出去再想点回来也来得及；
  - 只响应光标下方**最上层的普通应用窗口**（被其他窗口挡住的部分不会误弹），窗口太小（小于 320×240）、菜单栏区域和系统组件不触发；
  - 一旦插帧正在启动或运行，胶囊自动隐藏。
- **开关位置**：「设置 → 通用 → 画面悬浮信息 → 鼠标移到前台窗口时显示『一键插帧』悬浮按钮」，**默认开启**。
- **键盘替代方式**：不切窗口直接按 `Control+Option+F`，同样对当前前台窗口开始插帧，全屏游戏中也可用。

---

## 三、全新双栏主界面全解

<img src="../assets/2.0-main-light.png" width="880" alt="FrameGlide 2.0 浅色主界面" />

### 左栏：窗口列表与筛选

- **按应用浏览窗口**：每行显示应用高清图标、窗口/应用名与副标题（窗口标题、分辨率或全屏标识）。列表图标不再复用模糊的小尺寸缩略图，而是直读 `.icns` **高清母版图层**重采样成单图层精确像素图（30pt 图标 + 36pt 底衬），彻底解决部分应用图标（如千牛、WorkBuddy）发虚、毛边或视觉大小不一的问题。
- **搜索框**：按应用或窗口文字快速过滤。
- **三个等距筛选开关**：「只看收藏」「已隐藏」「其他空间」三等分均匀排布；「只看收藏」与「已隐藏」互斥，避免空列表困惑；右侧提示收藏的优先排在前面。
- **底部操作**：「打开本地视频…」直接打开内置播放器；底部左侧实时显示窗口数量与「双击开始，右键收藏/隐藏」提示，点击右侧刷新图标重新枚举窗口。

### 右栏：目标详情、场景与偏好

- **顶部状态与入口**：左侧状态胶囊显示「待开始 / 插帧中 / 已暂停」等状态；右上角「监测」打开管线监视窗口，「设置」打开设置中心；窗口标题旁是「收藏」开关按钮。
- **使用场景**（四种模式）：

  | 使用场景 | 节奏与倍率 | 适合对象 | 详细设置里的专属项 |
  | --- | --- | --- | --- |
  | **视频 · 按屏幕时序** | 自动匹配片源节奏与显示刷新时序 | 在线视频、本地视频、普通应用 | 工作分辨率（原始分辨率 / 限制到 960p）、插帧倍率 |
  | **手动倍率** | 指定 `2×`–`6×` 固定倍率 | 想手动锁定倍率的固定帧率内容 | 工作分辨率、插帧倍率（2×–6×） |
  | **游戏 · 低延迟** | 自动分配倍率，低延迟优先 | 游戏窗口、全屏游戏、游戏预览 | 呈现方式（同步 / 极速）、画面清晰度 |
  | **采集卡 · 预览** | 自动分配倍率 | 采集卡 / 投屏预览窗口（请选择已有预览窗口） | 呈现方式（同步 / 极速）、画面清晰度 |

- **每个应用独立记忆**：勾选「单独记忆此应用」后，该应用会独立保存自己的使用场景、倍率、清晰度、光流画质和呈现方式；CrossOver / Whisky 等 Wine 容器按具体游戏程序区分配置。取消勾选则回到共享设置（再次勾选可找回原独立配置），点「重置」将该应用恢复默认参数。
- **「你更在意什么？」三档偏好**：
  - **更跟手**：更低延迟优先，适合游戏与跟手操作；
  - **更平稳**：优先帧间隔均匀稳定，减少忽快忽慢与长短帧交替（示例默认档）；
  - **更清晰**：优先保留细节与色彩精度，适合剧情视频和画质优先场景。
  - 三档一键切换预设组合；手动微调详细设置后界面会提示当前为「自定义参数组合」。
- **「详细设置」折叠面板**（点击展开或收起，收起时右侧摘要实时显示当前组合，例如「自动 · 原始 · 标准」）：
  - **光流画质**：标准（全分辨率光流）、平衡（全分辨率压缩亮度层）、性能（半分辨率光流）三档；
  - **呈现方式**（游戏/采集卡模式）：**同步 · 默认**（优先帧间隔均匀）与 **极速 · 可能撕裂**（关闭垂直同步换更低延迟，可能出现撕裂与抖动）；
  - **画面清晰度**（游戏/采集卡模式）：`720p · 经典`、`720p · 清晰`、`900p · 高清`（游戏默认档）、`1080p · 精细`、`1440p · 高负载`，上限随窗口比例调整；
  - **工作分辨率 / 插帧倍率**（视频/手动模式）：限制插帧处理分辨率到原始或 960p（画面仍填满原窗口），或设定 2×–6× 倍率。
- **底部提示横幅与快捷键栏**：根据当前模式给出针对性提示（例如全屏游戏提示用快捷键不打断游戏），并常驻显示 `Control+Option+F 当前窗口插帧`、`Control+Option+S 开始 / 停止` 速记和「开始插帧」主按钮。
- **双击即插**：双击左栏任意窗口行，立即选中并开始插帧。

### 深色外观

<img src="../assets/2.0-main-dark.png" width="880" alt="FrameGlide 2.0 深色模式" />

深色外观下选中卡片仍保留主色渐变与左侧指示条，选中文字自动切为高对比亮色，长时间使用不费眼。

---

## 四、右键收藏与右键隐藏

- 在左侧列表任意一行**右键**，无需先选中，即可「收藏 / 取消收藏」或「隐藏『应用名』」。
- **稳定身份持久保存**：隐藏按应用 Bundle ID（Wine/CrossOver 下按具体游戏 exe）记录，不受窗口标题变化影响；默认列表和菜单栏窗口子菜单都会同步隐藏已隐藏项。
- **找回与恢复**：勾选左栏「已隐藏」集中查看已隐藏窗口（含其他空间），右键「取消隐藏」即可找回，原来的收藏状态也会保留。
- **只影响列表，不影响热键**：隐藏某个应用只是不在列表里显示，切到该应用窗口按热键或使用悬浮胶囊依然可以插帧。

---

## 五、游戏低延迟模式与详细设置实例

<img src="../assets/2.0-game-details.png" width="880" alt="游戏低延迟模式与展开详细设置" />

上图为选择「游戏」窗口并切到「游戏 · 低延迟」后展开「详细设置」的实际界面：默认采用性能档半分辨率光流、同步呈现与 `900p · 高清` 画面清晰度，底部提示横幅也会自动变为全屏快捷键提示。想进一步压低延迟可切到「极速 · 可能撕裂」，追求稳定帧间隔则保持「同步 · 默认」。

---

## 六、设置中心全部选项

### 「通用」与「快捷键」两页并排一览

<table>
  <tr><td width="50%"><img src="../assets/2.0-settings-general.png" alt="设置 - 通用" /></td><td width="50%"><img src="../assets/2.0-settings-shortcuts.png" alt="设置 - 快捷键" /></td></tr>
</table>

| 分组 | 选项 | 作用与默认状态 |
| --- | --- | --- |
| **启动与窗口** | 启动后仅显示菜单栏图标（不弹出主窗口） | 默认关闭；开启后适合常驻后台用快捷键/菜单栏唤起 |
| | 插帧开始后自动隐藏主窗口 | 默认关闭；开启后点开始插帧自动收起控制面板 |
| | 在菜单栏图标旁显示实时帧率 | 默认关闭；开启后菜单栏 ⚡ 图标旁直接显示实呈 FPS |
| **画面悬浮信息** | 浮条显示丢帧、长帧和 GPU 耗时 | 控制底部悬浮状态浮条的详细指标展示 |
| | 在画面右上角常驻统计面板 | 默认关闭；开启后在插帧画面右上角固定显示实时统计 |
| | 鼠标移到前台窗口时显示「一键插帧」悬浮按钮 | **默认开启**；即本文第二部分介绍的悬浮插帧胶囊 |
| **视频与权限** | 设为默认播放器 | 一键把内置「帧流播放器」设为系统视频默认播放器 |
| | 屏幕录制权限… | 向系统完整登记权限请求后自动打开「录屏与系统录音」页 |
| | 重新查看入门引导 | 随时重新打开三步入门引导窗口 |
| | 版本标识 | 页面右下角显示当前版本（如 `FrameGlide 2.0`） |

### 「快捷键」页：全部可自定义的全局快捷键

六项快捷键均支持单独修改修饰键（`Control / Option / Shift / Command` 组合下拉）、按键或选「关闭」，**修改后立即生效**，全屏游戏中也能触发：

| 功能 | 默认快捷键 | 说明 |
| --- | --- | --- |
| 对当前窗口开始 | `Control+Option+F` | 切到任意应用窗口即可一键开始插帧（游戏首选） |
| 开始或停止 | `Control+Option+S` | 开始/停止当前插帧 |
| 暂停或继续 | `Control+Option+P` | 临时暂停对比原画，再按恢复 |
| 同步或极速 | `Control+Option+M` | 在「同步」与「极速」呈现模式间快速切换 |
| 常驻统计 | `Control+Option+H` | 开关右上角常驻性能统计面板 |
| 退出帧流 | `Control+Option+Q` | 退出应用 |

- **冲突检测**：与系统或其他应用的快捷键冲突、或与其他快捷键重复时，状态列会提示占用原因并保留原快捷键，不会静默失效；正常生效显示「✓ 已生效」。
- **一键还原**：底部「恢复默认快捷键」可全部重置回默认。
- **界面键名统一**：正文与按钮提示统一写英文 `Control+Option+F` 这类组合名，菜单栏下拉右侧角标保留 macOS 原生符号画法。

---

## 七、菜单栏控制、性能监视与本地视频

### 菜单栏 ⚡ 快捷控制

- **状态图标与可选帧率**：菜单栏闪电图标用不同形状区分待机、插帧中、暂停和准备状态，可按需开启图标旁实时 FPS。
- **下拉菜单全功能**：查看当前目标与实呈帧率、开始/停止、暂停/恢复（对比原画）、同步/极速切换、统计开关、屏幕录制权限入口、设置与退出，以及按收藏优先排列的窗口子菜单（收藏的窗口带 ★ 并配高清小图标）。全程也可以只靠菜单栏操作，不用打开主窗口。

### 「监测」管线监视面板与悬浮统计

- 主界面右上角「监测」打开独立的 **「窗口插帧 · 监视」** 窗口，包含：
  - 当前运行判定结论标题与 4 张实时指标卡（采集帧率、呈现帧率、生成/倍率、耗时等）；
  - **灰：采集 / 蓝：呈现 / 绿：生成** 三色实时曲线图，直观看帧率抖动与生成情况；
  - 事件日志开关、「导出所选 JSON…」导出诊断记录、「清除测试记录…」和「打开目录」直达日志文件夹。
- 画面内另有两种轻量显示方式：底部状态浮条（可叠加丢帧、长帧和 GPU 耗时）和右上角常驻统计面板（通过快捷键 `Control+Option+H` 快速开关）。

### 内置「帧流播放器」与本地视频插帧

- 左下角「打开本地视频…」、菜单栏入口或入门引导里的「只播放本地视频」都能直接进入本地视频补帧，**只看本地视频不需要开启屏幕录制权限**。
- 播放能力：进度条跳转、全屏播放、单片循环、同目录自动连播、亮度增强（BrightnessBoost 暗部/亮度补偿），以及内置光流插帧。
- **字幕支持**：支持内嵌多音轨/内嵌字幕轨选择，以及加载 **SRT / VTT 外挂字幕**（兼容 UTF-8 / UTF-16 / GB18030 编码，加载后可在字幕菜单中与内嵌字幕切换）。通过「设置 → 通用 → 设为默认播放器」可将视频文件默认交给它打开。

---

## 八、入门引导与 macOS 15 权限适配

<img src="../assets/2.0-guide.png" width="880" alt="FrameGlide 入门引导" />

- **首次启动三步引导**：
  1. **授予屏幕录制权限**：实时显示授权状态（「✓ 已授权」），一键跳转系统设置；
  2. **选择常用使用场景**：游戏、视频或采集卡，后续随时可在主界面改；
  3. **快捷键一键控制**：直接告诉你前台开始/停止/暂停默认键位（可自定义）。
  底部提供「只播放本地视频」和「开始使用」两个分支。
- **macOS 15「录屏与系统录音」完整登记流程**：只打开系统设置网址时应用不会出现在列表里，因此软件每次点「去授权」都会先向 TCC 发起请求、等条目落库后再打开系统设置页，授权生效后自动刷新窗口列表（无需手动重启软件）。
- **权限跨版本稳定**：临时签名的指定代码要求（DR）绑定 **Bundle ID** 而不是每次编译变化的 cdhash，因此在同一安装位置升级重编译后屏幕录制权限继续有效。

---

## English Overview

**FrameGlide 2.0** (formerly WindowInterp) is a real-time frame interpolation tool for macOS windows, games, capture-card previews and local videos on Apple Silicon Macs running macOS 15 or later. It inserts motion-compensated frames while passing keyboard and mouse input straight through to the source window.

- **New identity & icon**: Rebranded to FrameGlide (帧流) with a new layered glass windows icon (no play triangle or hardcoded `×12` badge).
- **Hover quick-interpolation pill (new in 2.0)**: Hovering over the frontmost window reveals a small "插帧" pill at its top-right corner. Clicking it interpolates that window **without switching focus**. Configurable under Settings → General.
- **Redesigned dual-column UI**: Rounded gradient selection card, crisp ImageIO-decoded app icons, equal-width Favorite/Hidden/Other-Space filters, right-click favorite/hide, per-app profiles (isolated per Wine/CrossOver game), four scene modes (Video display-timed, Manual multiplier, Game low-latency, Capture preview), three one-click presets, collapsible advanced settings, and Light/Dark appearance support.
- **Full settings & hotkeys**: General toggles for startup behavior, menu-bar FPS, HUD stats, and hover pill; fully customizable global shortcuts (`Control+Option+F/S/P/M/H/Q` by default) with conflict detection and one-click reset.
- **Local video player & monitor**: Built-in interpolated video player with seeking, fullscreen, repeat, folder playback, brightness boost and SRT/VTT external subtitles; dedicated pipeline Monitor window with curves, event logs and JSON export.
