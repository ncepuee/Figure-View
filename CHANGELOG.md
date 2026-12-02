# Changelog

## [1.4.0] — Unreleased

- Figure View appears as a separate desktop plugin under the ID `figure-view`. Existing `rich-view` code blocks continue to work.
- The installation guide explains how to move settings and downloaded shape libraries from the old plugin folder.
- The currently released Rich Search integration discovers the old plugin ID. Searching attachments through Figure View requires Rich Search support for `figure-view`.

## [1.3.0] — 2026-12-02

### Added

- Windows desktop Visio can render selected VSDX pages at 300 DPI. Rich View tries native rendering automatically in a file tab and when a note block uses `render=visio`. If native export fails, the viewer uses the built-in renderer. Rich Search hits use the built-in renderer for shape highlighting.
- Rich View can follow Obsidian's language or use Simplified Chinese or English. Existing preview controls and status labels update when the setting changes.
- Added a versioned wiki, contribution and security guides, issue and pull request templates, and Windows and Linux CI.
- Added an independent version for the bundled Rich View Skill. The first fork version is 1.0.0 and documents native Visio previews.

## [1.2.1] — Upstream baseline

This fork is based on the upstream 1.2.1 tag. See the [upstream release notes](https://github.com/SdKay/obsidian-rich-view/releases/tag/1.2.1).
