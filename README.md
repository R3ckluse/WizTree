# WizTree · English edition

Find the folders and files taking up space on a drive. Explore a directory tree, search a flat file list, compare file types or zoom into a treemap. WizTree uses Rust and GPUI Kit with native scanning backends for Windows, macOS and Linux.

This is the English-language fork of [eyotang/WizTree](https://github.com/eyotang/WizTree). It is an independent open-source implementation, separate from the WizTree product by Antibody Software. This fork translates the desktop app, diagnostics, documentation and packaging. It still imports existing WizTree CSV files with Chinese headers.

![Demo disk usage by folder. Media uses 38 GiB, Projects 22 GiB, Downloads 12 GiB, Documents 9.125 GiB and Caches 7 GiB.](docs/media/wiztree-preview.png)

*Example treemap based on the [built-in demo](crates/desktop/src/appearance_smoke.rs). Each rectangle represents a folder. The demo uses fictional files and capacities. See [visual checks](docs/visual-design.md) to capture the native interface.*

## Try the English app

Build from this checkout with stable Rust, native development tools and a working graphics driver. Use Visual Studio C++ Build Tools and the Windows SDK on Windows, full Xcode with Metal tools on macOS and the [Linux development packages](.github/workflows/rust.yml) on Ubuntu.

```sh
git clone https://github.com/R3ckluse/WizTree.git
cd WizTree
cargo run --locked --release -p wiztree-desktop
```

## Install from a package

Choose an English build from [Releases](https://github.com/R3ckluse/WizTree/releases). Verify your download against `SHA256SUMS.txt`. Upstream downloads have their own language and release history.

- **Windows** Extract the ZIP and open `WizTree.exe`.
- **macOS 14 or later** Open the DMG for your processor, drag `WizTree.app` to Applications and open it from Launchpad. See the [first launch instructions](docs/releasing.md#first-launch-on-macos) for ad hoc signed builds.
- **Ubuntu 24.04 or later on x86_64** In the download directory, run `sudo apt install ./WizTree-0.1.3-ubuntu-amd64.deb` and open WizTree from the applications menu.

Desktop packages contain the app with its built-in scanner and documentation. The `disk-scan` command-line tool is for development and verification.

## Explore a drive

1. Choose a drive or folder and select **Scan**. Starting another scan clears the previous results. You can stop a scan with Esc.
2. Click a row to select it. Double-click a folder to expand or collapse it. Press Enter to browse it. In the treemap, click for details or double-click to enter a folder. Back and Forward restore your position without rescanning.
3. Search by wildcard, exclude patterns, minimum size or file type. Matching names and sizes only identify possible duplicates. WizTree does not compare contents.
4. Press Space to mark items across folders. Open **Review** to check them. Moving items to the system Trash requires confirmation. Hard links or shared blocks can reduce the space you recover.

| Action | Shortcut |
| --- | --- |
| Choose folder | Ctrl/Cmd+O |
| Search / edit path | Ctrl/Cmd+F / Ctrl/Cmd+L |
| Rescan | Ctrl/Cmd+R |
| Back / forward / up | Alt+Left / Alt+Right / Alt+Up |
| Toggle mark / review marks | Space / Ctrl/Cmd+Shift+M |
| Stop scan / leave edit mode | Esc |

## Scanning and privacy

Windows reads directory metadata in batches. Experimental NTFS MFT mode supports drives and folders and can request administrator access through UAC. macOS reads attributes in batches with a fallback for unsupported file systems. Linux uses buffered directory enumeration and queries relative to directory handles.

The scanner reads metadata locally and uses no scan database. It does not upload results. Recent paths, appearance preferences and diagnostics stay in your user settings directory. Exports and Trash operations require user action. See [Privacy](docs/privacy.md).

## Development

The workspace is based on upstream 0.1.2. GPUI Kit is pinned to 0.7.3 and Cargo.lock fixes dependency versions.

```sh
cargo test --locked --workspace
cargo clippy --locked --workspace --all-targets --all-features -- -D warnings
python3 tools/build_release.py
```

Scan times vary with permissions, hardware and cache state. MFT, very large trees and complex file systems need additional testing. The [platform notes](docs/platforms.md) and [validation record](docs/validation.md) distinguish upstream results from checks on this fork. See [packaging and installation](docs/releasing.md) for native builds.

## Credits and license

[MIT](LICENSE). Third-party licenses are preserved separately. The interaction design draws on [DiskTree](https://github.com/huacnlee/gpui-shell-benchs/tree/c0cb9ed9a154cee4ae958a1030630c1855f70f8b/apps/disktree) and uses [GPUI Kit](https://github.com/longbridge/gpui-kit). The upstream implementation uses no code, binaries or images from the original commercial application.
