# Changelog

All notable changes to PortHub are listed here. PortHub is an early preview; versions below 1.0 may change behavior.

## [0.0.3] - 2026-12-23

### Security

- PortHub refuses a ZIP whose two file lists disagree, or that lists a file twice or hides one. Nothing is written in that case.
- Secure connections no longer trust certificates whose signing keys have leaked (the distrusted emSign intermediates). PortHub 0.0.2 could accept them.
- Updated the ZIP library (`zip` 2.6.1 to 9.10.0), `cookie`, `serde_json` and `url`, and the development tools `vite`, `parse5` and `semver`, for published security advisories. PortHub never opened encrypted ZIP files or followed links inside them, so those two ZIP advisories did not affect it.

### Changed

- Links in the app point to the project's current address, `solvaris-studio/PortHub`.
- Updated Tauri to 2.12.5.
- Building from source needs Rust 1.89 or newer.

## [0.0.2] - 2026-10-18

### Added

- Library grid with generated cover art, search, console and installed filters, and sorting.
- Game page with a banner and one main button that changes with the state (Install, Play, Update). Install progress shows speed and time left.
- Game page tabs: Overview, Mods, Updates (changelog) and Files & advanced (open the install folder, add to Steam, uninstall).
- First-run guide that explains bring-your-own-ROM and lets you choose the library folder.
- Settings page (library folder, theme, language, update check on startup) and an About page.
- Dark, light and system themes.
- English and Hebrew, with full right-to-left layout.
- Uninstall, with an option to keep saves, configs and mods (moved to the library's `saved-data` folder).
- Notifications (toasts), plus clear empty and error states.
- Keyboard and gamepad navigation (arrow keys or D-pad, A to select, B or Escape to go back).

### Changed

- Changelogs are shown as sanitized markdown. HTML is never rendered, and only github.com links can be opened.
- New native commands each have their own Tauri permission. Folder pickers open from the Rust side.

### Known limitations

- Installers are not code-signed, so Windows SmartScreen may warn you.
- Gamepad navigation has not been tested on a real Steam Deck or controller.
- All catalog entries are still marked Unverified.

## [0.0.1] - 2026-10-17

First public early preview.

### Added

- Catalog of ports: Ship of Harkinian, 2 Ship 2 Harkinian and Zelda64Recomp.
- Local ROM check (SHA-1/MD5/SHA-256) against supported game versions. The file never leaves your computer.
- Verified installs from official GitHub Releases only. The SHA-256 must match GitHub's digest and the pinned checksum. Archives are extracted safely.
- Updates with changelog, keeping saves, configs and mods.
- Per-port mod and texture-pack management.
- Add to Steam (non-Steam shortcut, with a backup of `shortcuts.vdf`).
- Windows NSIS installer, Linux AppImage and .deb, with SHA256SUMS.

[0.0.3]: https://github.com/solvaris-studio/PortHub/releases/tag/v0.0.3
[0.0.2]: https://github.com/solvaris-studio/PortHub/releases/tag/v0.0.2
[0.0.1]: https://github.com/solvaris-studio/PortHub/releases/tag/v0.0.1
