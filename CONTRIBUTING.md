# Contributing to the Rich View fork

Use [the fork](https://github.com/ncepuee/obsidian-rich-view) for changes to its Windows native Visio preview and language options. Report issues specific to the original plugin to [upstream](https://github.com/SdKay/obsidian-rich-view).

## Development and review

1. Clone the fork and use Node.js 22 or newer. Run `npm ci`.
2. Before starting work on another device, run `git status --short --branch` and `git fetch --prune origin`. Update a clean branch with `git pull --ff-only`. Resolve divergence before pushing and preserve any local edits.
3. Work on a topic branch. Push incomplete work to that branch if you need to continue on another device.
4. Run `npm run lockfile:check`, `npm run build`, and `npm test`. Changes to viewer behavior should also be tested in Obsidian. Native Visio verification requires a Windows desktop with Microsoft Visio installed.
5. Open a pull request against the fork's `main`. Describe how you verified the change, link any issue, and wait for the Linux and Windows checks to pass before merging.

For reports involving confidential files, prepare a small synthetic diagram and a vault-relative example. Keep local plugin state, credentials, and generated files out of commits.

The [release checklist](RELEASE-CHECKLIST.md) covers publishing. Changes to the bundled agent skill belong under [skills/obsidian-rich-view](skills/obsidian-rich-view).

## Wiki maintenance

Maintain the [Wiki sources](docs/wiki/Home.md) in `docs/wiki/` and review changes through a pull request. Sync approved pages to the separate GitHub Wiki Git repository after updating its default branch with `git pull --ff-only`. In the hosted copies, use page names such as `Installation` in internal links. Keep `.md` links in this repository so the same pages are browsable from the source tree.

Before syncing, verify internal links, the current release, and the MIT license link. Keep examples vault-relative and exclude private paths, documents, and credentials. Check the public [GitHub Wiki](https://github.com/ncepuee/obsidian-rich-view/wiki) after the push.
