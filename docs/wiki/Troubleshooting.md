# Troubleshooting

## The block says the file was not found

Check that the file is inside the current vault, and use a vault-relative path with forward slashes. Include the extension `.drawio`, `.vsdx`, or `.pptx`. Compare the exact spelling with the file's name in Obsidian.

## The preview shows Visio fallback

Check that the installed files are from the fork and that Obsidian has reloaded the plugin. For a note preview, add `render=visio` to the block. For direct opening, enable the Visio file tab in Rich View and open the `.vsdx` from the file explorer. Native export requires Windows, desktop Obsidian, and a working desktop Microsoft Visio installation. Open the same drawing in Visio to confirm it loads. If the fallback persists, inspect the developer console for the **Rich View native Visio preview unavailable** message.

## The preview shows an older drawing

Check which copy the note references. If the drawing was edited outside the vault, copy the updated file to the linked vault location. If the vault copy was updated but the note has not refreshed, reopen the note or reload Obsidian.

## File tabs conflict with another plugin

In **Settings → Rich View → File tabs**, turn off Rich View's file-tab registration for the format handled by the other plugin. Reload Rich View after changing this setting.

## The viewer asks to download shape libraries

Install the libraries used by the draw.io diagram from the banner or in **Settings → Rich View → Shape libraries**. These libraries are used for draw.io shapes. Visio native rendering uses the installed Microsoft Visio application.

## Report a problem

Include the fork revision or release, operating system, Obsidian version, file type, and steps to reproduce. For a Visio rendering issue, include the displayed preview status and a minimal drawing you can share. Remove personal file paths and private file content from screenshots and logs. [Fork repository](https://github.com/ncepuee/obsidian-rich-view)
