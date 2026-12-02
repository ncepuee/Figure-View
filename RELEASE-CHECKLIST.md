# Release checklist

## Before tagging

- [ ] Decide the version and prepare `docs/releases/<version>.md` from the changelog for the release workflow. Record bundled skill version changes separately.
- [ ] Update `manifest.json`, `package.json`, `package-lock.json`, and `versions.json` together. `manifest.json` defines the plugin version.
- [ ] Verify `npm run lockfile:check`, `npm run build`, and `npm test` locally.
- [ ] Verify manual Obsidian installation, language switching, and a native Visio sample on Windows. Check the fallback when desktop Visio is unavailable.
- [ ] Merge the release PR into the fork's `main` after both CI checks pass. Update a clean local `main` with `git pull --ff-only`.

## Tag and publish

- [ ] Confirm that the remote does not already contain the intended tag or release.
- [ ] Create an annotated Git tag exactly equal to `manifest.json`'s version, with no leading `v`. Push only that tag to `origin` after confirming the remote is the fork.
- [ ] Check that the release workflow passes. Verify the GitHub release includes `main.js`, `manifest.json`, `styles.css`, and `SHA256SUMS.txt`. Compare the release notes against the reviewed changelog.
- [ ] Download the assets and verify their SHA-256 checksums and the install instructions in the README.

The tag convention follows [Obsidian's release format](https://docs.obsidian.md/Plugins/Releasing/Submit%20your%20plugin). This fork is distributed as a manual GitHub installation. The community listing belongs to the upstream plugin.
