# FAQ / 常见问题

## Do I need Microsoft Visio? / 必须安装 Visio 吗？

The built-in preview works without Visio. The native renderer requires Windows PowerShell and desktop Microsoft Visio on Windows.

普通预览无需安装 Visio。原生预览需要 Windows PowerShell 和 Microsoft Visio 桌面版。

## Can I edit a drawing from the preview? / 可以在预览中改图吗？

Use the external editor button to open the source file in the system default app. The native preview displays a PNG of the selected page. See [Native Visio preview](Native-Visio-Preview.md).

预览工具栏的外部编辑按钮会调用系统默认程序打开源文件。

## Does Rich Search work with Figure View? / Figure View 能与 Rich Search 搭配使用吗？

The current Rich Search release looks up the `rich-view` plugin ID. Searching attachments through Figure View 1.4.0 requires Rich Search to support `figure-view`.

当前发布的 Rich Search 按 `rich-view` 插件 ID 查找文件内容提供方。要通过 Figure View 1.4.0 搜索附件，需要 Rich Search 支持 `figure-view`。

## How do I keep the drawing visible in another Markdown editor? / 如何在其他 Markdown 编辑器中显示？

Export the drawing to SVG or PNG and use a standard Markdown image link. The `rich-view` code block renders in Obsidian with Figure View enabled.

可将图纸导出为 SVG 或 PNG，再用普通 Markdown 图片链接插入文档。

## Why are there three interface language choices? / 三个语言选项有什么区别？

**Follow Obsidian** uses the app's interface language when Figure View has a matching translation. **简体中文** and **English** select a language for the plugin only. See [Installation and settings](Installation.md).

「跟随 Obsidian」使用软件界面语言对应的译文。「简体中文」和 English 可为插件单独指定语言。
