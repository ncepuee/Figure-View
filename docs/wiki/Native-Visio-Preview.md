# Native Visio preview / Visio 原生预览

Native preview displays a selected drawing page as a PNG rendered by desktop Microsoft Visio. Use it when the drawing’s line styles, nodes, or text formatting matter.

## Open a file directly

In Obsidian desktop on Windows, enable `.vsdx` under **Settings → Figure View → File tabs**. Click the file in the vault's file explorer. Native rendering requires Windows PowerShell and desktop Microsoft Visio. Figure View writes the drawing copy and PNG in the Windows temporary directory for local export and attempts to remove them afterwards.

## Use native rendering in a note

With desktop Microsoft Visio installed, add `render=visio` to the block. Set the displayed page with `page=` and its exact name, or with `page-index=` and its one-based position.

~~~markdown
```rich-view
file=diagrams/system.vsdx|page=Overview|height=450|render=visio
```
~~~

The status bar reads **Visio native** or **Visio 原生预览** when the export succeeds. **Visio fallback** or **Visio 兼容预览** indicates that the viewer switched to the built-in renderer.

## What the preview supports

You can zoom, pan, change pages, and open the source in its default application via the toolbar. Use Visio or another compatible editor to modify the source. Changes to the vault file can refresh the preview. Changes to another copy outside the vault need to be copied into the vault first.

For publishing outside Obsidian, export the drawing as SVG or PNG and insert it as a normal image. [Microsoft's Visio export documentation](https://learn.microsoft.com/en-us/office/vba/api/visio.page.export)

## 中文操作要点

在可运行 Windows PowerShell 且已安装桌面版 Microsoft Visio 的 Windows 电脑上，直接点击库内文件列表中的 `.vsdx` 可尝试原生预览。导出在本机进行，图纸副本和 PNG 存于系统临时目录，导出结束后插件会尝试清理。笔记中需显式添加 `render=visio`。状态栏显示「Visio 原生预览」表示由 Visio 完成渲染，显示「Visio 兼容预览」表示已使用内置渲染器。需要改图时，从预览工具栏调用系统默认程序打开源文件。

- [Rendering architecture](Architecture-Overview.md)
- [Troubleshooting / 故障排查](Troubleshooting.md)
