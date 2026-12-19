# Changelog

All notable changes to flea-dropbox are listed here.

## 0.6.0 – 2026-12-19

### Added
- Rail row "Dropbox" under CLOUD (`rail-section`, refreshes every 30 s) with a Dropbox SVG mark (`mark.svg`).
  Opens the Dropbox folder (from `~/.dropbox/info.json`, falling back to `syncRoot` or `~/Dropbox`) and shows
  as off when the Dropbox daemon is stopped or paused. Designed to pair cleanly with `flea-gdrive` under a
  single `CLOUD` section when the built-in `flea.dropbox` plugin is disabled.

## 0.5.0 – 2026-12-17

### Changed
- Requires Flea 0.5.0 or later. All four menu entries now use `when.under` (Flea issue #383), so
  they appear only inside the Dropbox folder (file menu: every selected item; background menu: the
  open folder). Before, "Dropbox Selective Sync…" and "View on dropbox.com" also showed elsewhere.

### Added
- Setting "Dropbox folder" (`syncRoot`) for a Dropbox folder that is not `~/Dropbox`.

## 0.4.0 – 2026-11-21

### Added
- Partial selective sync. Excluded folders can be opened in the selective-sync window: their
  subfolders come from Dropbox's local copy of the remote tree (`nucleus.sqlite3`, read from a
  temporary copy; without it the window falls back to local folders only).
- Three-state checkbox: synced, partial (some subfolders excluded) and excluded. Ticking a
  subfolder of an excluded folder makes the parent partial and keeps its other subfolders excluded.
- Warning before applying when a folder that becomes partial holds loose files, which Dropbox
  will download (it excludes folders only).

### Changed
- Changes are applied as a diff of the exclusion list: removals first, then additions retried
  for up to 60 seconds until Dropbox accepts them; on timeout the removed exclusions are restored.

## 0.3.0 – 2026-11-04

### Changed
- The repository is now in English: manifest, code, comments, tests, README and docs.
- Menu labels are in English, because Flea manifests are not localized: "Exclude from Sync",
  "Dropbox Selective Sync…", "Copy Dropbox Link", "View on dropbox.com".

### Added
- Runtime texts follow Flea's language. Notifications, errors and the selective-sync window
  appear in Italian when Flea runs in Italian, otherwise in English.
- The dialog gets its language with `--lang` and its texts in the payload's `strings` field.
- Tests check that the English and Italian string tables have the same keys (44 tests in all).

## 0.2.1 – 2026-11-04

### Added
- "View on dropbox.com" in the background menu as well. It opens the current folder on
  dropbox.com, or the Dropbox home page outside Dropbox. It is hidden when several items are selected.

## 0.2.0 – 2026-11-04

### Added
- "Dropbox Selective Sync…" replaces the old "manage exclusions" action and keeps the same id, so
  existing key bindings still work. It always opens the window, even with no excluded folders and
  even outside Dropbox.
- Tree window (`picker.qml`): a tick means synced, excluded folders are marked, arrows expand folders,
  and flat search, Apply and Cancel are available.
- The tree is built breadth-first, up to 4 levels and 3000 nodes. Hidden folders are skipped, and
  excluded folders are always shown. When the node limit is hit, deep levels are cut, not top-level folders.
- Changes apply only to the top-most folders, through `dropbox-cli exclude add/remove`. A notification
  sums up the result.
- "View on dropbox.com" outside Dropbox opens https://www.dropbox.com/home.

### Fixed
- The dialog payload goes through a private file in `XDG_RUNTIME_DIR` instead of a command-line
  argument, which was limited to 128 KiB.

## 0.1.0 – 2026-11-03

First release: a port of the Strata Dropbox provider to Flea's plugin protocol.

### Added
- Four menu actions: exclude a folder from sync, manage excluded folders, copy a Dropbox link,
  and view on dropbox.com.
- JSON-lines protocol (hello, settings, run, cancel). An error fails only its own request; the
  process keeps running.
- Windows and the browser start through `systemd-run --user`, outside Flea's process group and
  memory limit.
- Plugin id `io.github.neuromante.flea-dropbox`. Install it from Git with `flea plugin add`.
- MIT license. The manifest declares every program the plugin runs.
