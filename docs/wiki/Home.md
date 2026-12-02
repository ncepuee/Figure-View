# Rich View Wiki / 知识库

Rich View previews draw.io, Visio, and PowerPoint files in Obsidian. This wiki covers the [public Rich View fork](https://github.com/ncepuee/obsidian-rich-view), including its bilingual interface and Windows native Visio rendering.

The fork and wiki are publicly readable. Use and redistribution of the plugin source follow the [MIT License](https://github.com/ncepuee/obsidian-rich-view/blob/main/LICENSE). Microsoft Visio is licensed separately.

## Get started / 开始使用

- [Installation and settings / 安装与设置](Installation.md) covers manual installation, interface language, and note embeds.
- [Native Visio preview / Visio 原生预览](Native-Visio-Preview.md) covers direct file tabs, note blocks, and how to confirm which renderer is in use.
- [Architecture / 架构说明](Architecture-Overview.md) explains the rendering paths, local export, and fallback.
- [Troubleshooting / 故障排查](Troubleshooting.md) and [FAQ / 常见问题](FAQ.md) cover common problems and format differences.

Windows 用户如已安装桌面版 Microsoft Visio，可在 Obsidian 文件列表中直接打开 `.vsdx` 使用原生预览。要在笔记中用同一渲染方式，在 `rich-view` 代码块中添加 `render=visio`。界面语言可在 Rich View 设置中单独切换。

## Project links / 项目链接

- [Release 1.3.0](https://github.com/ncepuee/obsidian-rich-view/releases/tag/1.3.0) · [All releases](https://github.com/ncepuee/obsidian-rich-view/releases) · [Changelog](https://github.com/ncepuee/obsidian-rich-view/blob/main/CHANGELOG.md)
- [English README](https://github.com/ncepuee/obsidian-rich-view/blob/main/README.md) · [中文 README](https://github.com/ncepuee/obsidian-rich-view/blob/main/README_CN.md)
- [Issues](https://github.com/ncepuee/obsidian-rich-view/issues) · [Contributing](https://github.com/ncepuee/obsidian-rich-view/blob/main/CONTRIBUTING.md) · [Upstream](https://github.com/SdKay/obsidian-rich-view)
