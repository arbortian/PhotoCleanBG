<div align="center">
  <img src="icon.png" width="112" height="112" alt="ShotErase · PhotoCleanBG Icon" />
  <h1>ShotErase 照片去杂（PhotoCleanBG）</h1>
  <p>
    <strong>100% 本机离线 AI 去路人 / 去杂物 · 画质提亮 · 比例裁剪 · 质感文字 · 原图无损 <code>_Shot</code> 副本</strong><br />
    <em>100% Offline On-Device Photo Object Removal, Highlight-Safe Enhancement, Cropping &amp; Typography for macOS &amp; iPhone</em>
  </p>

  <p>
    <a href="#简体中文"><strong>简体中文</strong></a> &nbsp;|&nbsp;
    <a href="#english"><strong>English</strong></a> &nbsp;|&nbsp;
    <a href="https://github.com/arbortian/PhotoCleanBG/releases/download/v2.0.0/PhotoCleanBG-2.0.0-Universal.dmg"><strong>下载 macOS v2.0.0 DMG</strong></a> &nbsp;|&nbsp;
    <a href="https://arbortian.github.io/PhotoCleanBG/"><strong>产品主页 / Website</strong></a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/macOS-v2.0.0%20Universal%20(macOS%2014%2B)-0A84FF?logo=apple" alt="macOS v2.0.0 Universal" />
    <img src="https://img.shields.io/badge/Apple%20Notarized-Developer%20ID%20Accepted-34C759?logo=apple" alt="Apple Notarized" />
    <img src="https://img.shields.io/badge/iPhone-v1.0.0%20(In%20App%20Store%20Review)-F59E0B?logo=apple" alt="iPhone App Store Review" />
    <img src="https://img.shields.io/badge/AI-Core%20ML%20Big--LaMa%20(Offline)-38BDF8" alt="Core ML Offline" />
    <img src="https://img.shields.io/badge/Watermark%20%26%20Ads-None-10B981" alt="No Watermark or Ads" />
  </p>
</div>

> **仓库说明 / Note**：本公开仓库用于发布已完成苹果公证的 **macOS 安装包**、产品图文说明与官网页面（不含源码）。  
> This public repository hosts the **Apple-notarized macOS installer**, documentation, and website (source code is not included here).

---

## 界面实测预览 · Visual Showcase

### macOS v2.0.0 深色暗房工作台（Darkroom Workspace）

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/mac-erase.png" alt="macOS Darkroom Brush Erase" />
      <br />
      <strong>1. 暗房画布 · 涂抹路人与杂物</strong><br />
      <sub>Darkroom Canvas · Paint over passersby &amp; clutter with sky-blue brush</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/mac-compare.png" alt="macOS Split-Wipe Before & After Compare" />
      <br />
      <strong>2. 实时分屏滑杆对比（快捷键 C）</strong><br />
      <sub>Real-time Split-Wipe Compare (Press C) · Seamless Core ML Big-LaMa inpainting</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="docs/screenshots/mac-workspace.png" width="88%" alt="macOS Contact Sheet Batch Workspace" />
      <br />
      <strong>3. 工作台网格视图 · 批量管理与 <code>_Shot</code> 非破坏性保存</strong><br />
      <sub>Contact Sheet Workspace · Batch organize, track <code>_Shot</code> exports, and instant SQLite indexing for 1,000+ photos</sub>
    </td>
  </tr>
</table>

### iPhone 端实测（v1.0.0 · App Store 审核中）

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/iphone-erase.png" width="66%" alt="iPhone Brush Erase" />
      <br />
      <strong>手指涂抹去路人 / 雪糕筒</strong><br />
      <sub>Finger Brush &amp; Eraser · Pinch Zoom 1×–5×</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/iphone-compare.png" width="66%" alt="iPhone Before & After Compare" />
      <br />
      <strong>局部无损修复 · 另存 <code>_Shot</code> 副本</strong><br />
      <sub>Local Full-Res Repair · Non-Destructive <code>_Shot</code> Copy</sub>
    </td>
  </tr>
</table>

---

<a id="简体中文"></a>
## 简体中文说明

### macOS v2.0.0 更新亮点

- **全新深色暗房界面（Darkroom UI）**：统一 46px 顶部工具栏、`#0A0A0C` 中性黑暗房画布、可收起左侧缩略图队列（`⌘\`）、全屏网格工作台，以及右侧 **消除 / 画质 / 裁剪 / 格式文字** 四大模块。
- **千图大文件夹秒开（两阶段 SQLite + 后台缩略图管线）**：导入包含数百至上千张照片的文件夹时，先将路径与基础信息写入本地 SQLite WAL 数据库立即开始修图；可见区缩略图优先插队加载，其余缩略图在后台限流生成，并在执行 Core ML AI 消除等重任务时自动让路。
- **内置离线 AI 消除（无需 Python / 无需联网）**：内置 8-bit 量化 `LaMaBig512` Core ML 模型，结合局部上下文裁剪与羽化融合，仅重绘涂抹区域，未涂抹部分 100% 保留原图画质与边缘细节；支持 Apple Vision 自动区分前景主体与背景路人。
- **高光保护画质增强**：提供「柔和提亮」「一键通透」与 5 项精细微调（中灰提亮、暗部去灰、通透度、降噪锐化、自然鲜艳），提亮人像和暗部的同时压住高光不过曝。
- **10 种摄影比例裁剪 & 内置质感字体**：支持自由及常见横竖屏比例裁剪；内置手写体、楷体、得意黑、思源宋体等授权字体与胶囊底框文字。
- **非破坏性 `_Shot` 副本保存**：点击「保存 `_Shot`」（`⌘S`）或工作台批量导出时，会在原图同目录生成 `<原文件名>_Shot.jpg`，绝不覆盖原文件；同一张照片重复保存只更新该 `_Shot` 副本，不制造重复废片。

### 下载与安装（macOS）

- **系统要求**：macOS 14.0+（Apple Silicon M 系列 & Intel 通用包）
- **最新正式版**：[v2.0.0 Release 页面](https://github.com/arbortian/PhotoCleanBG/releases/tag/v2.0.0)
- **直接下载**：[PhotoCleanBG-2.0.0-Universal.dmg](https://github.com/arbortian/PhotoCleanBG/releases/download/v2.0.0/PhotoCleanBG-2.0.0-Universal.dmg)

安装步骤：
1. 下载 `PhotoCleanBG-2.0.0-Universal.dmg`（已完成 Apple Developer ID 签名与苹果公证，可直接打开）。
2. 双击打开 DMG 镜像，将 **`PhotoClean.app`** 拖入 **`Applications`（应用程序）** 文件夹。
3. 支持拖入单张照片、整个文件夹，或右键图片「打开方式」直接启动，全程离线使用。

**DMG SHA-256 校验码（v2.0.0）**：
```text
95fd6cc78f2bcc2b51caa63c73b366feed5f40b36bffcc410a37f5c4a242a2b6
```

### 常用快捷键

| 功能 | 快捷键 / 操作 |
| --- | --- |
| 打开照片或文件夹 | `⌘O` / 拖入窗口 / 拖到程序坞图标 |
| 切换对比原图 | `C` 或 `⌘K`（或按住工具栏对比查看） |
| 调整画笔大小 | `[` 缩小 / `]` 放大 |
| 画布平移与缩放 | 按住 `Space` 拖拽平移；触控板双指捏合或滚轮缩放 |
| 收起 / 展开左侧队列 | `⌘\` |
| 撤销 / 重做 | `⌘Z` / `⇧⌘Z` |
| 保存 `_Shot` 副本 / 另存为 | `⌘S` / `⇧⌘S` |

### 隐私声明

- **100% 本地离线**：所有图像识别、Core ML 消除、调色、裁剪与文字渲染均在你的 Mac 或 iPhone 本地完成。
- **零数据上传与零追踪**：不联网、无需账号、无广告、无水印、不收集任何个人数据或照片。
- **问题反馈**：[GitHub Issues](https://github.com/arbortian/PhotoCleanBG/issues)

---

<a id="english"></a>
## English Documentation

### What's New in macOS v2.0.0

- **Redesigned Darkroom UI**: Unified 46px toolbar, neutral `#0A0A0C` darkroom canvas, collapsible filmstrip queue (`⌘\`), Contact Sheet batch Workspace, and a 4-tab inspector (**Erase · Enhance · Crop · Text**).
- **Instant Large-Folder Indexing (Two-Phase SQLite + Background Thumbnails)**: Drop a folder of 1,000+ photos and start editing immediately—file paths and metadata index into local WAL SQLite in milliseconds while visible thumbnails decode first and background backfill pauses automatically during heavy Core ML tasks.
- **100% Offline AI Inpainting**: Bundled 8-bit quantized `LaMaBig512` Core ML model runs completely on-device with context-preserving local cropping and feathered blending—keeping untouched areas at 100% original resolution. Includes offline Apple Vision main-subject vs. passerby detection.
- **Highlight-Safe Enhancement**: Built-in **Bright & Clear** and **One-Tap Enhance** presets plus 5 fine-tune sliders (Midtone Brighten, Black-Floor Dehaze, Clarity, Noise-Aware Sharpen, Vibrance) designed to lift shadows without blowing out skies or highlights.
- **Aspect Cropping & Bundled Typography**: 10 photography aspect presets plus custom styled captions with curated open-source fonts and optional pill backdrops.
- **Non-Destructive `_Shot` Copies**: Saving (`⌘S`) or batch-exporting writes `<filename>_Shot.jpg` next to your original without ever overwriting it; re-saving the same photo updates that same `_Shot` file cleanly.

### Download & Install (macOS)

- **Requirements**: macOS 14.0+ (Universal Binary for Apple Silicon & Intel)
- **Latest Release**: [v2.0.0 Release Notes](https://github.com/arbortian/PhotoCleanBG/releases/tag/v2.0.0)
- **Direct Download**: [PhotoCleanBG-2.0.0-Universal.dmg](https://github.com/arbortian/PhotoCleanBG/releases/download/v2.0.0/PhotoCleanBG-2.0.0-Universal.dmg)

Installation:
1. Download `PhotoCleanBG-2.0.0-Universal.dmg` (signed with Developer ID and notarized by Apple).
2. Open the `.dmg` and drag **`PhotoClean.app`** into **`Applications`**.
3. Drag & drop photos or entire folders, or right-click any image → *Open With* → `ShotErase` / `照片去杂`.

**DMG SHA-256 Checksum (v2.0.0)**:
```text
95fd6cc78f2bcc2b51caa63c73b366feed5f40b36bffcc410a37f5c4a242a2b6
```

### Keyboard Shortcuts

| Action | Shortcut / Gesture |
| --- | --- |
| Import photos or folder | `⌘O` / Drop onto window or Dock icon |
| Toggle split-wipe Compare | `C` or `⌘K` |
| Adjust brush size | `[` smaller / `]` larger |
| Pan & zoom canvas | Hold `Space` + drag; pinch or scroll wheel to zoom |
| Toggle left queue rail | `⌘\` |
| Undo / Redo | `⌘Z` / `⇧⌘Z` |
| Save `_Shot` copy / Save As | `⌘S` / `⇧⌘S` |

### Privacy & Support

- **100% On-Device**: Zero cloud uploads, zero accounts, zero analytics/ads, and zero watermarks.
- **Website**: [https://arbortian.github.io/PhotoCleanBG/?lang=en](https://arbortian.github.io/PhotoCleanBG/?lang=en)
- **Support & Feedback**: [GitHub Issues](https://github.com/arbortian/PhotoCleanBG/issues)
