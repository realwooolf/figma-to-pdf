# figma-to-pdf

**中文** | [English](#english)

Claude Code skill：将 Figma 设计稿导出成**可以控制大小的高清 PDF**。

支持两种导入方式，自动采样估算体积，按需压缩打包，保留渐变和颜色，无锯齿无波浪纹。

## 安装

```bash
npx skills add realwooolf/figma-to-pdf
```

## 使用

在 Claude Code 中输入 `/figma-to-pdf`，或提到以下关键词自动触发：

> 打包成PDF、作品集PDF、portfolio PDF、压缩PDF、Figma导出、figma to pdf

## 功能

**两种导入方式**
- **从 Figma 链接导入**（Professional / Organization / Enterprise 账号）：粘贴文件链接，自动按画布从左到右顺序导出所有 Frame
- **从本地文件夹导入**：在 Figma 手动导出 PNG 2x 后，给 Claude 文件夹路径直接打包

**大小控制**
- 自动采样 5 张图，估算三档预期体积
- 高清（quality=92）/ 均衡（quality=85）/ 压缩（quality=75）
- 支持自定义目标 MB，自动调参命中

**技术保障**
- 使用 `img2pdf` 零转码嵌入，不产生渐变波浪纹
- 动态计算每张图的 DPI 并嵌入元数据，所有页面统一 10 英寸宽，高度按各自比例自动适配
- 不用 PyMuPDF / Ghostscript，不破坏复杂布局

## 注意事项

- Figma 链接导入需要 **Professional 以上账号**，且文件需放在**团队项目**里（放在个人草稿会按免费账号限速）
- 导出顺序按画布**从左到右**排列，导出前请确认 Frame 横向摆放顺序正确
- Page 内不能有多余 Frame，所有顶层 Frame 都会被导出

---

## English

Claude Code skill: Export Figma designs to a **high-quality PDF with controllable file size**.

Supports two import modes, auto-samples images to estimate output size, compresses and packages with no banding or aliasing.

## Installation

```bash
npx skills add realwooolf/figma-to-pdf
```

## Usage

Type `/figma-to-pdf` in Claude Code, or mention keywords like:

> portfolio PDF, figma to pdf, export PDF, compress PDF, Figma export

## Features

**Two import modes**
- **From Figma link** (Professional / Organization / Enterprise accounts): paste a file link, frames are exported automatically in left-to-right canvas order
- **From local folder**: manually export PNG 2x from Figma, then provide the folder path for packaging

**Size control**
- Auto-samples 5 images to estimate size at three quality levels
- High (quality=92) / Balanced (quality=85) / Compressed (quality=75)
- Custom target MB supported — parameters are tuned automatically

**Quality assurance**
- Uses `img2pdf` for lossless embedding — no gradient banding or wave artifacts
- DPI is calculated dynamically per image and embedded as metadata, so all pages share a consistent 10-inch width with height adapting to each frame's aspect ratio
- No PyMuPDF / Ghostscript — complex layouts are preserved

## Notes

- Figma link import requires a **Professional or above account**, and the file must be in a **team project** (files in personal Drafts are rate-limited as Starter)
- Export order follows canvas **left-to-right** — confirm your frame layout before exporting
- All top-level frames in the page will be exported — remove any extra frames beforehand
