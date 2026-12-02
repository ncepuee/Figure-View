# Troubleshooting / 故障排查

## The block cannot find the file / 代码块找不到文件

Confirm that the file is inside the current vault. Check the spelling and extension and use forward slashes in the vault-relative path. See the [embed example](Installation.md#embed-a-file-in-a-note).

## The preview says Visio fallback / 显示 Visio 兼容预览

1. Check the versions in **Settings → Community plugins**. Use the fork's [1.3.0 release](https://github.com/ncepuee/obsidian-rich-view/releases/tag/1.3.0) or a later release that includes the feature.
2. When previewing in a note, confirm that the block includes `render=visio`. For direct opening, confirm that Rich View handles `.vsdx` in **File tabs**.
3. Confirm that this is desktop Obsidian on Windows and that the same file opens in desktop Microsoft Visio.
4. If the issue persists, inspect Obsidian's developer console for **Rich View native Visio preview unavailable**. Remove personal paths and drawing content before sharing logs.

笔记中的原生预览需要 `render=visio`。直接打开文件时，检查 Rich View 的 Visio 文件标签页开关。两种入口均需要 Windows 桌面版 Obsidian 和可用的 Microsoft Visio。

## The preview shows an older drawing / 预览未更新

Check which copy the note refers to. If you edit a separate file outside the vault, copy the updated file into the linked vault location. If the vault file changed and the view has not refreshed, reopen the file or reload Obsidian.

## Another plugin opens the file / 文件被其他插件打开

Under **Settings → Rich View → File tabs**, choose the formats Rich View should handle, then reload the plugin. If another plugin also registers the same extension, configure that plugin before reopening the file.

## The viewer asks for shape libraries / 提示下载图形库

Install the missing draw.io libraries from the notice or under **Settings → Rich View → Shape libraries**. Native Visio rendering uses the installed Microsoft Visio application.

## Report a problem / 提交问题

Include the fork release or revision, operating system, Obsidian version, relevant format, and steps to reproduce. For Visio, include the preview status and, if possible, a small synthetic drawing. Remove confidential file contents, local machine paths, and credentials from attachments. [New issue](https://github.com/ncepuee/obsidian-rich-view/issues/new/choose) · [Security reports](https://github.com/ncepuee/obsidian-rich-view/blob/main/SECURITY.md)
