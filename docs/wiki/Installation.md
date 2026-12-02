# Installation and settings / 安装与设置

## Install the fork

1. Use Obsidian 1.8.7 or newer. Download `main.js`, `manifest.json`, and `styles.css` from the same [fork release](https://github.com/ncepuee/obsidian-rich-view/releases/latest).
2. Back up any installed Rich View files. The fork uses the same `rich-view` plugin ID as upstream. Copy the three release files into the vault's `.obsidian/plugins/rich-view/` directory. If you set a different Obsidian configuration directory for the vault, use its `plugins/rich-view/` folder.
3. Reload Obsidian and enable Rich View under **Settings → Community plugins**.

To build from source, run `npm ci` and `npm run build`. Install the generated `main.js` with that checkout's `manifest.json` and `styles.css`. Follow [the repository README](https://github.com/ncepuee/obsidian-rich-view/blob/main/README.md) for build requirements.

## Set the interface language

In **Settings → Rich View → Interface language**, choose **Follow Obsidian**, **简体中文**, or **English**. This changes plugin labels and messages. The language of the drawing and of the rest of Obsidian stays as configured in those applications.

## Embed a file in a note

Put the file inside the vault and use its vault-relative path, including the file extension. Use `page=` for the exact page name or `page-index=` for the one-based position. To open the source in the system default app, use the external editor button in the preview toolbar.

~~~markdown
```rich-view
file=diagrams/system.vsdx|page-index=1|height=400
```
~~~

See [Native Visio preview](Native-Visio-Preview.md) for native rendering requirements and settings.

## 中文操作要点

从同一 [fork Release](https://github.com/ncepuee/obsidian-rich-view/releases/latest) 下载三个插件文件，备份旧版本后放入当前仓库的 `.obsidian/plugins/rich-view/`。重新加载 Obsidian 并启用 Rich View。在插件设置的「界面语言」中选择「跟随 Obsidian」、「简体中文」或 English。嵌入文件时，`file=` 使用从仓库根目录开始的相对路径，`page-index=1` 表示第一页。
