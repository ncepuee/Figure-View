# Architecture overview / 架构说明

A Rich View file tab and a `rich-view` block share the same viewers. The file tab receives an Obsidian file reference. A note block resolves its `file=` value inside the vault. Both can select a page and share fit, zoom, and pan controls.

## Visio rendering paths

| Entry point | Renderer |
| --- | --- |
| Open a `.vsdx` file tab on Windows desktop | Tries the local Microsoft Visio renderer and falls back to the built-in renderer if needed |
| Use `render=visio` in a note block | Requests the local Microsoft Visio renderer and falls back if needed |
| Embed a Visio file without `render=visio` | Uses the built-in renderer |
| Open a Visio result from Rich Search | Uses the built-in renderer for shape-level highlighting |

The native renderer starts a background Visio instance, opens a temporary copy read-only with macros and events disabled, and exports the page to PNG at 300 DPI. It caches page images in memory by drawing contents and page ID. The process runs locally and does not upload the drawing. The displayed image supports zoom and pan. The toolbar can open the original file in its default application.

## 中文摘要

文件标签页和笔记代码块共用查看器。原生模式在本机生成 Visio 页面图像，并按文件内容及页面 ID 缓存。内置模式可在没有桌面版 Visio 时使用，也支持 Rich Search 的图形高亮。

- [Native Visio preview / 使用方法](Native-Visio-Preview.md)
- [Microsoft Visio Page.Export](https://learn.microsoft.com/en-us/office/vba/api/visio.page.export)
