# Troubleshooting / 故障排查

## The block cannot find the file / 代码块找不到文件

Confirm that the file is inside the current vault. Check the spelling and extension and use forward slashes in the vault-relative path. See the [embed example](Installation.md#embed-a-file-in-a-note).

## The preview says Visio fallback / 显示 Visio 兼容预览

1. Check that **Figure View** is enabled in **Settings → Community plugins**. The fork’s legacy 1.3.0 also has native Visio and appears as **Rich View**.
2. When previewing in a note, confirm that the block includes `render=visio`. For direct opening, confirm that Figure View handles `.vsdx` in **File tabs**.
3. Confirm that this is desktop Obsidian on Windows. Check that Windows PowerShell is available and that the file opens in desktop Microsoft Visio.
4. If the issue persists, inspect Obsidian's developer console for **Rich View native Visio preview unavailable**. Remove personal paths and drawing content before sharing logs.

笔记中的原生预览需要 `render=visio`。直接打开文件时，检查 Figure View 的 Visio 文件标签页开关。两种入口均需要桌面版 Obsidian、Windows PowerShell 和桌面版 Microsoft Visio。

## The preview shows an older drawing / 预览未更新

Check which copy the note refers to. If you edit a separate file outside the vault, copy the updated file into the linked vault location. If the vault file changed and the view has not refreshed, reopen the file or reload Obsidian.

## Another plugin opens the file / 文件被其他插件打开

Under **Settings → Figure View → File tabs**, choose the formats Figure View should handle, then reload the plugin. If both Figure View and Rich View are enabled, disable one of them and reopen the file.

## The viewer asks for shape libraries / 提示下载图形库

Install the missing draw.io libraries from the notice or under **Settings → Figure View → Shape libraries**. Native Visio rendering uses the installed Microsoft Visio application.

## Report a problem / 提交问题

Include the fork release or revision, operating system, Obsidian version, relevant format, and steps to reproduce. For Visio, include the preview status and, if possible, a small synthetic drawing. Remove confidential file contents, local machine paths, and credentials from attachments. [New issue](https://github.com/ncepuee/figure-view/issues/new/choose) · [Security reports](https://github.com/ncepuee/figure-view/blob/main/SECURITY.md)
