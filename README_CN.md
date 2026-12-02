<h1 align="center">Figure View</h1>

<p align="center">
  <strong>中文</strong> · <a href="README.md">English</a>
</p>

<p align="center"><strong>在 Obsidian 中预览 Visio、draw.io 和 PowerPoint，支持 Windows 上的 Visio 原生渲染。</strong></p>

<p align="center">
  <a href="https://openai.com/codex/"><img alt="Codex 代码支持" src="https://img.shields.io/badge/Codex-Code_Support-orange"></a>
  <a href="https://openai.com/"><img alt="GPT-6 Agent 参与 1.4.0" src="https://img.shields.io/badge/GPT--6-Agent_used%401.4.0-412991"></a>
  <a href="https://www.hust.edu.cn/"><img alt="HUST Created Location（创建地点）" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fgist.githubusercontent.com%2Fncepuee%2Fe394cf76b255550ed1db93e6a0f69ae1%2Fraw%2FHUSTBadge.json"></a>
  <a href="https://github.com/ncepuee/figure-view"><img alt="GitHub stars" src="https://img.shields.io/github/stars/ncepuee/figure-view?logo=github"></a>
</p>

<p align="center">
  <a href="https://github.com/ncepuee/figure-view/actions/workflows/ci.yml"><img alt="持续集成" src="https://github.com/ncepuee/figure-view/actions/workflows/ci.yml/badge.svg"></a>
  <a href="https://github.com/ncepuee/figure-view/releases/latest"><img alt="最新版本" src="https://img.shields.io/github/v/release/ncepuee/figure-view?display_name=tag&amp;logo=github"></a>
  <a href="LICENSE"><img alt="MIT 许可证" src="https://img.shields.io/github/license/ncepuee/figure-view?color=blue"></a>
  <a href="#安装"><img alt="Obsidian 1.8.7 或更高版本" src="https://img.shields.io/badge/Obsidian-1.8.7%2B-7C3AED?logo=obsidian&amp;logoColor=white"></a>
  <a href="#windows-visio-原生预览"><img alt="Windows Visio 原生渲染" src="https://img.shields.io/badge/Native_Visio-Windows-0078D4"></a>
</p>

<div align="center">

<p>
  <a href="#功能">功能</a> ·
  <a href="#演示">演示</a> ·
  <a href="#使用方法">使用方法</a> ·
  <a href="#在标签页中打开文件">标签页</a> ·
  <a href="#配合-rich-search-搜索">搜索</a> ·
  <a href="#三方图形库">三方图形库</a> ·
  <a href="#操作方式">操作方式</a> ·
  <a href="#设置项">设置项</a> ·
  <a href="#安装">安装</a> ·
  <a href="https://github.com/ncepuee/figure-view/wiki">Wiki</a> · <a href="CHANGELOG.md">更新日志</a>
</p>

<table>
  <thead>
    <tr><th colspan="3">上游作者的其他插件</th></tr>
    <tr><th>插件</th><th>简介</th><th>安装页</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="https://github.com/SdKay/obsidian-rich-table"><b>Rich Table</b></a></td>
      <td>笔记里的类电子表格，外加 Excel 查看器；可被 Rich Search 搜索</td>
      <td><a href="obsidian://show-plugin?id=rich-table">在 Obsidian 中打开</a></td>
    </tr>
    <tr>
      <td><a href="https://github.com/SdKay/obsidian-rich-search"><b>Rich Search</b></a></td>
      <td>
        <b>搜索：</b>范围、正则、全词、历史记录<br/>
        <b>跨文件：</b>能搜 draw.io、Visio、PowerPoint 文件里的文字，打开时标出命中位置
      </td>
      <td><a href="obsidian://show-plugin?id=rich-search">在 Obsidian 中打开</a></td>
    </tr>
  </tbody>
</table>

</div>

在笔记里直接看 draw.io、Visio 和 PowerPoint 文件。能缩放、平移、翻页、点图形链接。Word、CAD 等格式后面再加。

![Figure View 功能概览](docs/overview.gif)

---

Figure View 是 [Rich View 上游项目](https://github.com/SdKay/obsidian-rich-view) 的公开 fork，采用 [MIT 许可证](LICENSE)。1.4.0 安装后在 Obsidian 中显示为 **Figure View**，插件 ID 为 `figure-view`。现有的 `rich-view` 代码块可以继续使用。

## 功能

- **嵌进笔记**：用 `rich-view` 代码块。插入一个空块，点 **导入文件** 就行。
- **支持 draw.io、Visio、PowerPoint**：`.drawio`、`.vsdx`、`.pptx`。
- **Visio 原生渲染**：在已安装 Microsoft Visio 的 Windows 上可用。
- **界面语言**：可跟随 Obsidian，或选择简体中文、英语。
- **缩放、平移、放大镜**。幻灯片一次一页，始终完整显示。
- **页面标签**：图表的各页、幻灯片都能切换。
- **单独标签页打开**：在文件列表里点一下就开，不用写代码块。
- **图形链接**：给 draw.io 图形挂笔记或网址。
- **固定视图**：把页、缩放、位置存进代码块。
- **三方图形库**（AWS、Azure、GCP、Cisco 等）按需下载。
- **全屏**、可调高度和**深色模式**。需要桌面版 Obsidian。

---

## 演示

<!-- 添加演示：将 GIF 按下方各注释中的文件名保存到 docs/，删除“即将推出”一行以及图片行两侧的注释标记。 -->

### 嵌进笔记

插入一个空的 `rich-view` 块，点 **导入文件**，选个文件就完事。

> 🎬 *演示 GIF 即将推出*
<!-- ![内嵌文件演示](docs/demo-01-embed.gif) -->

### 缩放、平移与固定视图

滚轮缩放，拖动平移，小字用放大镜看。固定一下，视图就存住了。

> 🎬 *演示 GIF 即将推出*
<!-- ![缩放平移与固定视图演示](docs/demo-02-zoom-pin.gif) -->

### 幻灯片与多页

幻灯片和图表的页面都用标签切换。

> 🎬 *演示 GIF 即将推出*
<!-- ![幻灯片与多页演示](docs/demo-03-pages.gif) -->

### 标签页打开

在文件列表里点一下文件，就全尺寸打开。

> 🎬 *演示 GIF 即将推出*
<!-- ![标签页打开演示](docs/demo-04-tab.gif) -->

### 图形链接与图形库

悬停在图形上点 ✎ 加链接。缺图形库时，一键下载。

> 🎬 *演示 GIF 即将推出*
<!-- ![图形链接与图形库演示](docs/demo-06-links-libraries.gif) -->

---

## 使用方法

文件放仓库里哪都行，用 `rich-view` 代码块嵌进来。最省事：插入一个**空**块，点 **导入文件**。

也可以自己写：

````markdown
```rich-view
file=my-diagram.drawio
```
````

其他参数都是 `key=value`，用 `|` 隔开，顺序随意：

````markdown
```rich-view
file=my-diagram.drawio|page=my_page|height=600|zoom=80|offset=190,34
```
````

| 键 | 示例 | 作用 |
|----|------|------|
| `file` | `file=my-diagram.drawio` | 必填。仓库路径或文件名。 |
| `page` | `page=my_page` | 按页名指定页（图表）。默认第一页。 |
| `page-index` | `page-index=2` | 按位置指定页或幻灯片，从 1 数。设了 `page=` 就忽略它。 |
| `height` | `height=600` | 高度，单位像素。默认 400。 |
| `zoom` | `zoom=80` | 初始缩放（%）。默认自动适配。 |
| `offset` | `offset=190,34` | 初始平移位置（图表）。默认居中。 |

---

### Windows Visio 原生预览

在可运行 Windows PowerShell 且已安装桌面版 Microsoft Visio 的 Windows 上，直接打开 `.vsdx` 时，Figure View 会使用 Visio 导出 300 DPI 的 PNG。在笔记中使用同一渲染器，可在代码块加上 `render=visio`。

    ```rich-view
    file=diagrams/system.vsdx|page-index=1|height=400|render=visio
    ```

Figure View 通过 Windows PowerShell 在后台调用 Visio，将图纸副本和导出的 PNG 写入 Windows 系统临时目录。副本以只读方式打开，导出结束后插件会尝试清理这两个文件。Figure View 不会上传图纸。原生预览支持缩放、平移、翻页及打开原文件。PowerShell 或 Visio 不可用，或导出失败时，插件自动使用内置渲染器。macOS 和 Linux 使用内置渲染器。

## 在标签页中打开文件

在文件列表里点 `.drawio`、`.vsdx` 或 `.pptx`，它会在普通标签页里打开，缩放、平移、分页和内嵌时一样。
在 Windows 上，Visio 文件优先使用可用的原生预览。

不想用？在 **设置 → Figure View → 文件标签页** 里关掉对应格式，比如想让别的插件打开 `.drawio`。改完要重载插件才生效。

---

## 配合 Rich Search 搜索

当前发布的 [Rich Search](https://github.com/SdKay/obsidian-rich-search) 按插件 ID `rich-view` 查找文件内容提供方。要通过 Figure View 1.4.0 搜索 draw.io、Visio 和 PowerPoint 文件内容，需要 Rich Search 增加对 `figure-view` 的支持。

---

## 三方图形库

图表用到 AWS、Azure、GCP、Cisco、IBM 等额外图形库时，查看器会提示下载。选择**下载**后，Figure View 通过 `raw.githubusercontent.com` 从 draw.io 官方仓库获取所需的图形库和 SVG 资源，并缓存到库中。内置资源和已缓存的资源可离线使用。

**设置 → Figure View → 图形库** 里可以：
- 按类别浏览、下载官方库
- **Auto-detect from vault**：自动找出你的图表都需要哪些库
- 设**自定义文件夹**放自己的图形

---

## 操作方式

查看器下方是状态栏：左边是页面标签，然后是缩放比例，右边是一排图标按钮。

| 图标（悬停看提示） | 作用 |
|------|------|
| 🔍 **放大镜** | 开关放大镜（图表） |
| **自动适配查看器大小** | 整页适配当前查看器 |
| 📌 **将当前视图…固定到代码块** | 把页、缩放、位置存进代码块 |
| 📂 **切换到其他文件** | 让这个代码块指向别的文件 |
| ↗ **用系统默认程序打开** | 用系统默认应用打开 |
| ⤢ **全屏** | 铺满屏幕（Esc 退出） |
| **拖动底边** | 调整高度 |

| 手势 | 图表 | 幻灯片 |
|------|------|--------|
| **滚轮** | 缩放（或 Ctrl+滚轮，见设置） | 滚动 |
| **Ctrl + 滚轮** | 缩放 | 缩放 |
| **拖动** | 平移 | 放大后用滚动条 |
| **双指捏合** | 缩放（触屏） | — |
| **双击** | 回到初始视图 | — |

**小技巧：** 调到想要的视图，点图钉图标。代码块会自动更新，以后每次打开笔记都是这个视图。固定之后双击会回到固定的视图；想重新自动适配，点“自动适配查看器大小”，再固定一次。

### 幻灯片

一次一页，用编号标签切换。幻灯片始终完整显示，高度缩小它会重新适配。Ctrl+滚轮放大，再用滚动条移动。没有动画和切换效果。

### 图形链接

悬停在 draw.io 图形上点 **✎**，可以链接到笔记或网址。点图形就跳转（用哪种点击看 **Click behavior**）。

### 放大镜

点 🔍，一个放大镜会跟着光标走。**+ / -** 调大小，滚轮照常缩放。按 **Esc** 或点别处退出。

---

## 深色模式

跟着 Obsidian 主题走，不用设置。

---

## 设置项

| 设置 | 作用 |
|------|------|
| **界面语言** | 跟随 Obsidian、简体中文或 English。 |
| **缩放快捷键** | 滚轮直接缩放，还是 Ctrl+滚轮缩放。 |
| **点击行为** | 直接点击还是 Ctrl+点击来跳转图形链接。 |
| **文件标签页** | 按格式设置是否用 Figure View 标签页打开文件。改完重载插件生效。 |
| **自定义图形库目录** | 放你自己图形的仓库文件夹。 |
| **图形库** | 下载官方库，或从仓库自动检测。 |

---

## 安装

Figure View 1.4.0 需要桌面版 Obsidian 1.8.7 或更高版本。从 [1.4.0 发布页](https://github.com/ncepuee/Figure-View/releases/tag/1.4.0)下载 `main.js`、`manifest.json` 和 `styles.css`，一起放入 `.obsidian/plugins/figure-view/`，也可以使用相同版本的源码构建。具体步骤见[安装与迁移指南](docs/wiki/Installation.md)。

已发布的 [1.3.0](https://github.com/ncepuee/figure-view/releases/tag/1.3.0) 使用插件 ID `rich-view`，安装目录为 `.obsidian/plugins/rich-view/`。如果同一库已启用 [Rich View 上游版本](https://community.obsidian.md/plugins/rich-view)或分支的 1.3.0，先停用旧插件，再启用 Figure View 1.4.0。

---

## 已知限制

- draw.io 的表格和扩展图形集里，有些图形渲染得不完美。
- Visio：箭头统一画成一种三角形；填充和线型是近似的；椭圆弧会画成直线；不读图形上的超链接；没有轮廓的文本框不会画出来（所以也搜不到）。不支持旧版 `.vsd`。
- Visio 里指定的字体，你电脑上装了才会用，没装就用系统字体。
- PowerPoint：没有动画和切换效果；SmartArt、图表、内嵌字体只能尽力渲染；不支持旧版 `.ppt`。
- 不支持 `![[file.drawio]]` 这种嵌入写法，请用代码块。
- 实时预览里退出代码块编辑时，页面可能会轻微跳一下。

---

## 开发

```bash
npm install
npm run dev     # 监听构建
npm test        # 单元测试
npm run lint
npm run build   # 类型检查 + 生产构建
```

参阅[查看器架构](docs/wiki/Architecture-Overview.md)、[贡献指南](CONTRIBUTING.md)和[发布清单](RELEASE-CHECKLIST.md)。

---

## Agent Skill

仓库里带了一个 [skill](skills/obsidian-rich-view/SKILL.md)，给 AI 编程助手用（Claude Code、Cursor、Codex、Copilot 等[很多](https://github.com/vercel-labs/skills)）。装好后，它能直接在笔记里嵌入图表或幻灯片，改页码、缩放、高度，或者把代码块指向另一个文件，不用你去查语法。

```bash
# 交互式选择要装给哪些助手
npx skills add ncepuee/figure-view

# 或者装到全局（-g），指定一个助手
npx skills add ncepuee/figure-view -g -a claude-code

# 之后更新到新版本
npx skills update
```

只会装 skill 文件（三个很小的 Markdown），不会下载插件，也不会把整个仓库拷进去。不加 `-g` 就只装到当前项目。手动安装：把 `skills/obsidian-rich-view` 文件夹复制到你的助手的 skills 目录。

然后对助手说：*"把 system.drawio 嵌进这篇笔记，页面选 Overview"*。

---

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=ncepuee/figure-view&type=Date)](https://star-history.com/#ncepuee/figure-view&Date)

---

## 许可证

[MIT](LICENSE) © 2026 [sdking.xing](https://github.com/SdKay)

---

## 反馈

问题和建议：[GitHub Issues](https://github.com/ncepuee/figure-view/issues)

---

## 代码来源

本仓库基于 [SdKay 的 Rich View 原仓库代码](https://github.com/SdKay/obsidian-rich-view) 修改。
