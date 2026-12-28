# Changelog

## 0.1.3 · First English edition

- Translate the interface, diagnostics, documentation and installer text into English.
- Retain compatibility with Chinese CSV headers and Unicode file names.
- Use the built-in demo data for the English treemap illustration.

## 0.1.2 · 2026-10-15 (upstream)

- Windows directory scans use the smaller `FILE_FULL_DIR_INFO` structure to skip unused file IDs and DOS short names.
- MFT mode supports selected folders. A standard window can request elevation through UAC and scan in a new administrator window. Canceling keeps the existing results.
- Remember the MFT preference and identify elevated windows in the title bar.
- Block repeated scans and cleanup while authorization is pending. Validate the target as a local NTFS directory and quote Chinese characters, spaces and trailing backslashes correctly.
- Include the app version, target folder, requested mode and privileges in local scan diagnostics.
- The repeat measurements used a warm cache. No comparison with cleared system caches was performed.

## 0.1.1 · 2026-10-15 (upstream)

- Switch Ubuntu to a standard DEB. APT handles installation, upgrades, removal, dependencies and desktop integration.
- Embed the app icon in the Windows executable and use the same branding on macOS, Ubuntu and the main window.
- Exclude the development CLI from desktop packages. The app still uses the built-in scanner.
- Document the app-specific macOS quarantine command in the release notes and DMG.
- Verify Windows icon resources and test Ubuntu installation, reinstallation and removal through the package manager.
- Leave scan algorithms and performance code unchanged.

## 0.1.0 · 2026-10-15 (upstream)

- Tie cleanup confirmation to the main window lifetime. This fixes a macOS exit issue when closing the window with confirmation open.
- Unify light and dark themes, segmented controls, selection feedback and collapsible filters.
- Add a native demo screenshot using fictional data to the upstream README.
- Check extracted packages and scan totals. Inspect the mounted macOS app and test an isolated Linux installation.
- Fix directory component matching in cross-platform tests and update checks for current Rust lint rules.
- Add native scanning backends and cancellable background scans.
- Provide a folder tree, file search, type statistics and a hierarchical treemap.
- Add a details sidebar, navigation history, marks across folders and review before cleanup.
- Clear stale results on a new scan and use asynchronous folder selection to avoid reentering native dialogs.
- Support CSV import and export, saved snapshots and PNG treemap export.
- Remap build paths, package source separately and check licenses and privacy.

Upstream tested scanning, queries and desktop interactions on Windows and in CI across all three platforms. MFT is experimental. Shared storage affects recoverable space. The macOS package was signed ad hoc and was not notarized by Apple.
