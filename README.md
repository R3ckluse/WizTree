<h1 align="center">
  <img src="crates/desktop/assets/WizTree.png" width="64" alt=""><br>
  WizTree
</h1>

<p align="center">
  <strong>Where did all that disk space go?</strong><br>
  Scan a drive, zoom into the biggest folders and review what you want to remove.
</p>

<p align="center">
  <a href="https://github.com/R3ckluse/WizTree/releases/latest#:~:text=Windows%20x64"><img src="docs/media/download-windows.svg" alt="Download Windows x64 ZIP from the latest release"></a>
  <a href="https://github.com/R3ckluse/WizTree/releases/latest#:~:text=macOS%2014"><img src="docs/media/download-macos.svg" alt="Download macOS DMG for Apple silicon or Intel from the latest release"></a>
  <a href="https://github.com/R3ckluse/WizTree/releases/latest#:~:text=Ubuntu%2024.04"><img src="docs/media/download-linux.svg" alt="Download Linux DEB for Ubuntu x64 from the latest release"></a>
</p>

<p align="center">
  <a href="https://github.com/R3ckluse/WizTree/releases/latest">Latest English release</a> · Pick a file under <strong>Assets</strong>.<br>
  <strong>Code → Download ZIP</strong> is source code only.
</p>

![Example treemap of an 88.125 GiB disk. Media accounts for 38 GiB and Projects for 22 GiB.](docs/media/wiztree-preview.png)

*Each block is a folder. On this [demo disk](docs/visual-design.md), Media alone takes up 43% of the space.*

## Pick the right file

Match the end of the filename under **Assets**. Check the download against `SHA256SUMS.txt` before opening it.

| System | Filename ends in | First launch |
| --- | --- | --- |
| Windows x64 | `windows-x86_64.zip` | Extract the ZIP and open **WizTree.exe**. The executable is unsigned. |
| macOS 14+ · Apple silicon | `macos-arm64.dmg` | Drag **WizTree.app** into Applications. |
| macOS 14+ · Intel | `macos-x86_64.dmg` | Drag **WizTree.app** into Applications. |
| Ubuntu 24.04+ x64 | `ubuntu-amd64.deb` | Install the DEB and open **WizTree** from the app menu. |

Both Mac builds are signed ad hoc and have not been notarized by Apple. See [first launch on macOS](docs/releasing.md#first-launch-on-macos).

## From scan to cleanup

1. **Scan a drive or folder.** Press Esc to stop. Starting a new scan clears the last result.
2. **Follow the largest blocks.** Double-click a folder in the treemap to explore it. Go back without rescanning, or switch to the file list and filter by size, type or wildcard.
3. **Mark files with Space.** Open **Review** to check your selections across folders. WizTree asks before moving anything to the system Trash.

WizTree flags possible duplicates by name and size. It does not compare file contents. Hard links and shared blocks can also change how much space you recover.

Scans read metadata locally. WizTree keeps no scan database and uploads no results. Recent paths, preferences and diagnostics stay in your settings directory. On Windows, experimental NTFS MFT scans may request administrator access. [Privacy](docs/privacy.md) · [Platform notes](docs/platforms.md)

<details>
<summary>Keyboard shortcuts</summary>

| Action | Windows / Linux | macOS |
| --- | --- | --- |
| Choose a folder | Ctrl+O | Cmd+O |
| Search | Ctrl+F | Cmd+F |
| Edit path | Ctrl+L | Cmd+L |
| Rescan | Ctrl+R | Cmd+R |
| Back / forward / up | Alt+← / → / ↑ | Option+← / → / ↑ |
| Toggle mark | Space | Space |
| Review marks | Ctrl+Shift+M | Cmd+Shift+M |
| Stop scan or leave edit mode | Esc | Esc |

</details>

<details>
<summary>Build and test from source</summary>

Use stable Rust and a working graphics driver. Install Visual Studio C++ Build Tools and the Windows SDK on Windows, Xcode with Metal tools on macOS, or the [Linux development packages](.github/workflows/rust.yml) on Ubuntu.

```sh
git clone https://github.com/R3ckluse/WizTree.git
cd WizTree
cargo run --locked --release -p wiztree-desktop
```

```sh
cargo test --locked --workspace
cargo clippy --locked --workspace --all-targets --all-features -- -D warnings
python3 tools/build_release.py
```

The desktop app includes its scanner. The separate `disk-scan` CLI is for development and verification.

[Validation](docs/validation.md) · [Packaging](docs/releasing.md) · [Changelog](CHANGELOG.md)

</details>

## About this edition

This English fork of [eyotang/WizTree](https://github.com/eyotang/WizTree) translates the app, diagnostics, docs and packages. It still imports CSV files with Chinese headers. This project is independent of Antibody Software's commercial WizTree.

Built with Rust and [GPUI Kit](https://github.com/longbridge/gpui-kit). Interaction design inspired by [DiskTree](https://github.com/huacnlee/gpui-shell-benchs/tree/c0cb9ed9a154cee4ae958a1030630c1855f70f8b/apps/disktree). [MIT license](LICENSE) · Third-party components retain their own licenses.
