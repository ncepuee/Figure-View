# Installation and settings / 安装与设置

## Install Figure View 1.4.0

1. Use desktop Obsidian 1.8.7 or newer. Get `main.js`, `manifest.json`, and `styles.css` from the same Figure View 1.4.0 release or source build. Check that `manifest.json` specifies `"id": "figure-view"`.
2. Put all three files into the vault's `.obsidian/plugins/figure-view/` folder, or into `plugins/figure-view/` within the vault's custom configuration directory.
3. Disable any enabled Rich View or fork 1.3.0 installation in the same vault, then reload Obsidian and enable **Figure View** under **Settings → Community plugins**. The two plugin IDs each have their own settings, but the plugins handle the same note blocks and file extensions.

To build from source, run `npm ci` and `npm run build`. Install the generated `main.js` with the same checkout's `manifest.json` and `styles.css`. See the [repository README](https://github.com/ncepuee/figure-view/blob/main/README.md) for build requirements.

## Keep settings from version 1.3.0

The public [1.3.0 release](https://github.com/ncepuee/figure-view/releases/tag/1.3.0) uses `rich-view` as the plugin ID. Its three release assets belong in `.obsidian/plugins/rich-view/`.

To reuse your settings and downloaded shape libraries in 1.4.0, close Obsidian, back up both plugin folders, then copy the old `data.json` and, if present, the `stencils/` folder from `.obsidian/plugins/rich-view/` to `.obsidian/plugins/figure-view/`. Start Obsidian again and enable Figure View. Existing `rich-view` blocks work as written.

## Set the interface language

In **Settings → Figure View → Interface language**, choose **Follow Obsidian**, **简体中文**, or **English**. This changes the plugin labels and messages.

## Embed a file in a note

Put the file inside the vault and use its vault-relative path, including the file extension. Use `page=` for the exact page name or `page-index=` for the one-based position. To open the source in the system default app, use the external editor button in the preview toolbar.

~~~markdown
```rich-view
file=diagrams/system.vsdx|page-index=1|height=400
```
~~~

See [Native Visio preview](Native-Visio-Preview.md) for native rendering requirements and settings.

## 中文安装与迁移

Figure View 1.4.0 需要桌面版 Obsidian 1.8.7 或更高版本。将同一 1.4.0 发布包或源码构建中的 `main.js`、`manifest.json` 和 `styles.css` 放入库内的 `.obsidian/plugins/figure-view/`，并确认清单中的 ID 为 `figure-view`。如果使用自定义配置目录，请在该目录下使用 `plugins/figure-view/`。

已发布的 1.3.0 仍使用 `rich-view` 插件 ID，其安装包应放在 `.obsidian/plugins/rich-view/`。如需沿用旧设置和已下载的图形库，可关闭 Obsidian 并备份两个插件目录，再将旧目录中的 `data.json` 和已有的 `stencils/` 复制到新目录。重新打开 Obsidian，在同一个库中先停用旧版或上游 Rich View，再启用 Figure View。

现有的 `rich-view` 代码块无需修改。在 Figure View 设置的「界面语言」中可选择「跟随 Obsidian」、「简体中文」或 English。嵌入文件时，`file=` 采用相对库根目录的路径，`page-index=1` 表示第一页。
