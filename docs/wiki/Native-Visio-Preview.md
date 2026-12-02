# Native Visio preview on Windows

Native preview displays desktop Microsoft Visio's PNG export in a file tab or a note. This preserves Visio's appearance when line styles, node symbols, or text formatting differ in the built-in renderer.

## Open a Visio file directly

In Obsidian desktop on Windows, click a `.vsdx` in the vault's file explorer. With desktop Visio installed and the `.vsdx` file tab enabled in Rich View, it opens with native preview. Results opened from Rich Search use the built-in renderer for shape highlighting.

## Enable it for a note block

Use Obsidian desktop on Windows with Microsoft Visio installed and activated. Place the `.vsdx` file inside your vault, then add `render=visio`:

~~~markdown
```rich-view
file=diagrams/system.vsdx|page=Overview|height=450|render=visio
```
~~~

Choose a page by exact name with `page=` or by one-based position with `page-index=`. The status below the image reads **Visio native** or **Visio 原生预览** when native export was used.

## Rendering and editing

Rich View starts a background Visio instance and opens a temporary copy read-only, with macros and events disabled. It exports the selected page at 300 DPI. The resulting preview is cached in memory by file contents and page ID. The source drawing remains in the vault and can be opened with the toolbar's external editor action.

The PNG retains Visio's exported page appearance. The preview supports zoom, pan, and page selection. Shape-level hit testing and highlighting use the built-in renderer. If Visio is unavailable or export fails, the viewer uses its built-in renderer and shows the fallback status.

For publishing outside Obsidian, export the figure from Visio and use the resulting SVG or PNG as a normal Markdown image.

See [Troubleshooting](Troubleshooting.md) if the native status does not appear. [Microsoft Visio export documentation](https://learn.microsoft.com/en-us/office/vba/api/visio.page.export)
