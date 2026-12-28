<div align="center">
  <img src="icon.png" width="104" height="104" alt="ShotErase · PhotoCleanBG Icon" />
  <h1>ShotErase 照片去杂（PhotoCleanBG for Mac）</h1>
  <p>
    <strong>100% 本机离线 AI 去路人 / 去杂物 · 实时对比 · 原图无损 <code>_Shot</code> 副本</strong><br />
    <em>100% Offline AI Passerby &amp; Object Removal for macOS — Fast, Private, Zero Watermarks</em>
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
    <img src="https://img.shields.io/badge/AI-Core%20ML%20Big--LaMa%20(Offline)-38BDF8" alt="Core ML Offline" />
    <img src="https://img.shields.io/badge/Watermark%20%26%20Ads-None-10B981" alt="No Watermark or Ads" />
  </p>
</div>

> **仓库说明 / Note**：本公开仓库仅提供已完成苹果公证的 **macOS 安装包**、使用说明与产品主页（不含源码）。  
> This public repository hosts the **Apple-notarized macOS installer**, documentation, and website (source code is not included here).

---

## 实测效果 · Preview

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/mac-erase.png" alt="macOS Darkroom Brush Erase" />
      <br />
      <strong>1. 涂抹标出路人与杂物</strong><br />
      <sub>Brush over passersby or clutter in the Darkroom canvas</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/mac-compare.png" alt="macOS Split-Wipe Compare" />
      <br />
      <strong>2. 本机离线消除 · 实时滑杆对比（C）</strong><br />
      <sub>Instant on-device Core ML repair &amp; split-wipe compare (C)</sub>
    </td>
  </tr>
</table>

---

<a id="简体中文"></a>
## 简体中文

### 核心功能

- **涂抹即消（100% 本地离线）**：内置量化 Core ML `LaMaBig512` 模型，无需联网、无需 Python，涂抹路人或杂物几秒还原干净画面，未涂抹区域 100% 保留原图画质。
- **原图无损 `_Shot` 副本**：按下 `⌘S` 另存为同目录 `<原文件名>_Shot.jpg`，绝不覆盖原图；同一张照片重复保存只更新该副本。
- **千图大文件夹秒开**：导入上千张照片目录时秒级写入本地 SQLite 索引并立即开始修图，后台渐进生成缩略图（AI 修复时自动让路）。
- **高光保护提亮 · 比例裁剪 · 质感文字**：暗房工作台一站式完成修图，导出全程无广告、无水印。

### 下载与安装

- **支持设备**：macOS 14.0+（Apple Silicon & Intel 通用包）
- **安装包下载**：[PhotoCleanBG-2.0.0-Universal.dmg](https://github.com/arbortian/PhotoCleanBG/releases/download/v2.0.0/PhotoCleanBG-2.0.0-Universal.dmg)（[Release 详情](https://github.com/arbortian/PhotoCleanBG/releases/tag/v2.0.0)）
- **安装步骤**：下载并打开 DMG，将 **`PhotoClean.app`** 拖入 **`Applications`（应用程序）** 即可使用（已完成 Developer ID 签名与苹果公证）。

```text
SHA-256: 95fd6cc78f2bcc2b51caa63c73b366feed5f40b36bffcc410a37f5c4a242a2b6
```

### 常用快捷键

- `⌘O` / 拖入文件或文件夹：导入照片
- `[` / `]`：缩小 / 放大画笔
- `C`：切换分屏滑动对比
- `Space + 拖拽` / 捏合滚轮：平移与缩放画布
- `⌘Z` / `⇧⌘Z`：撤销 / 重做
- `⌘S`：保存 `_Shot` 副本

### 隐私与反馈

- **零上传**：所有图像识别与修复全部在本机完成，不收集任何个人数据或照片。
- **问题反馈**：[GitHub Issues](https://github.com/arbortian/PhotoCleanBG/issues)

---

<a id="english"></a>
## English

### Key Features

- **100% Offline AI Inpainting**: Powered by an on-device Core ML `LaMaBig512` model—no cloud uploads, no Python setup, zero watermarks, and 100% original resolution preserved outside erased regions.
- **Non-Destructive `_Shot` Output**: Pressing `⌘S` saves `<filename>_Shot.jpg` alongside your original without ever overwriting it; saving again updates that same `_Shot` file cleanly.
- **Instant Large-Folder Loading**: Directories with 1,000+ photos index immediately into local SQLite while thumbnails stream cleanly in the background (pausing automatically during AI erasure).
- **Highlight-Safe Enhance, Crop & Text**: Lift shadows cleanly, frame with aspect presets, and add captions inside one darkroom workspace.

### Download & Install

- **Requirements**: macOS 14.0+ (Universal Binary for Apple Silicon & Intel)
- **Download**: [PhotoCleanBG-2.0.0-Universal.dmg](https://github.com/arbortian/PhotoCleanBG/releases/download/v2.0.0/PhotoCleanBG-2.0.0-Universal.dmg) ([Release Notes](https://github.com/arbortian/PhotoCleanBG/releases/tag/v2.0.0))
- **Install**: Open the `.dmg` and drag **`PhotoClean.app`** into **`Applications`** (Developer ID signed & Apple notarized).

```text
SHA-256: 95fd6cc78f2bcc2b51caa63c73b366feed5f40b36bffcc410a37f5c4a242a2b6
```

### Shortcuts

- `⌘O` / Drag & drop files or folders: Import photos
- `[` / `]`: Adjust brush size
- `C`: Toggle split-wipe Compare
- `Space + drag` / Pinch or scroll: Pan & zoom canvas
- `⌘Z` / `⇧⌘Z`: Undo / Redo
- `⌘S`: Save `_Shot` copy

### Privacy & Support

- **Zero Uploads**: All processing happens locally on your Mac—no accounts, no analytics, and no ads.
- **Website**: [https://arbortian.github.io/PhotoCleanBG/?lang=en](https://arbortian.github.io/PhotoCleanBG/?lang=en) · **Issues**: [GitHub Issues](https://github.com/arbortian/PhotoCleanBG/issues)
