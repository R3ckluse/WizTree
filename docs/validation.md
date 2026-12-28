# Validation scope

These results come from **upstream 0.1.2**. They do not establish that the English fork has passed the same checks.

- **Windows** passed 87 workspace tests, formatting checks, strict Clippy, release compilation and local native interaction tests.
- **Linux** passed native scanner, query and storage tests on Ubuntu CI. Xvfb ran the actual GPUI interface for keyboard and scan lifecycle checks. A separate WSLg run launched the packaged app and completed a scan.
- **macOS** passed native tests and package checks on Intel and Apple Silicon. Apple Silicon CI also passed interaction checks in the AppKit/GPUI interface.
- **Desktop coverage** included GPUI keyboard routing, holding Space, deduplication of marks, history and scroll restoration, treemap depth, review before cleanup, canceling and reopening confirmation, closing the window with confirmation open, clearing old results and discarding stale responses.
- **Package coverage** included Windows icon resources, Ubuntu DEB paths, dependencies, icons and isolated install, reinstall and removal. The macOS checks inspected the app, architecture, signature and Applications shortcut on a read-only DMG. The development CLI from the same native build verified 2,055 files, Chinese paths, CSV output, matching single-worker and multi-worker results, missing directory errors and skipped symbolic links. Desktop packages omit the CLI.

## Limits

Automation does not cover every native picker interaction, DPI setting, font, graphics driver, system Trash behavior or complex permission scenario. Interaction tests stop short of confirming real removal and leave fixture files intact.

Windows regression checks cover the revised metadata query, UAC cancellation, result retention, repeated launch prevention, native argument parsing and file counts across batches. Upstream also manually confirmed that an elevated window opened and an MFT scan of a selected subfolder matched the directory backend. The tests do not automate UAC consent.

Warm-cache runs cannot establish first-scan performance. Upstream did not compare runs after clearing system caches. Small CI fixtures do not support performance comparisons with other products.

Upstream used an ad hoc macOS signature without Apple notarization. Gatekeeper distribution acceptance remains unverified. Public packages must pass content and developer path checks. This record excludes developer machine details and raw scan data.
