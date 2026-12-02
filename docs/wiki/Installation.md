# Install and configure

## Install the fork

Use Obsidian 1.8.7 or newer. For a published fork build, download `main.js`, `manifest.json`, and `styles.css` from the same [fork release](https://github.com/ncepuee/obsidian-rich-view/releases). The fork uses the existing `rich-view` plugin ID. Back up your installed plugin files before replacing them. Place the three files in the vault's `.obsidian/plugins/rich-view/` directory, or use the equivalent folder if the vault has a custom configuration directory. Reload Obsidian and enable Rich View in **Settings → Community plugins**.

If a release has yet to be published, build the branch that contains the desired fork features with `npm ci` and `npm run build`, then install the generated `main.js` together with that checkout's `manifest.json` and `styles.css`. Build setup follows the [repository README](https://github.com/ncepuee/obsidian-rich-view).

## Set the interface language

In **Settings → Rich View → Interface language**, choose **Follow Obsidian**, **简体中文**, or **English**. The selection controls labels and messages in Rich View. Diagram content and Obsidian's own language use their existing settings.

## Embed a file

Move or copy the file to the vault. Set `file=` to its vault-relative path. For a Visio example, insert the following into a note:

~~~markdown
```rich-view
file=diagrams/system.vsdx|page-index=1|height=400
```
~~~

Use `page=` followed by the exact page name, or `page-index=` followed by its one-based position. The right side of the preview toolbar opens the linked file with the system's default application.

See [Native Visio preview on Windows](Native-Visio-Preview.md) for the optional Visio renderer.
