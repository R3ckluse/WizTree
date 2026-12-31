# WizTree · English edition

Scan a drive, zoom into the biggest folders and review what you want to remove.

[Download the latest release for Windows, macOS or Linux](https://github.com/R3ckluse/WizTree/releases/latest) · [Changelog](CHANGELOG.md)

## Pick the right file

Match the end of the filename under **Assets**. Check the download against `SHA256SUMS.txt` before opening it.

| System | Filename ends in | First launch |
| --- | --- | --- |
| Windows x64 | `windows-x86_64.zip` | Extract the ZIP and open **WizTree.exe**. The executable is unsigned. |
| macOS 14+ · Apple silicon | `macos-arm64.dmg` | Drag **WizTree.app** into Applications. |
| macOS 14+ · Intel | `macos-x86_64.dmg` | Drag **WizTree.app** into Applications. |
| Ubuntu 24.04+ x64 | `ubuntu-amd64.deb` | Install the DEB and open **WizTree** from the app menu. |

Both Mac builds are signed ad hoc and have not been notarized by Apple. See [first launch on macOS](docs/releasing.md#first-launch-on-macos).

![Example treemap of an 88.125 GiB disk. Media accounts for 38 GiB and Projects for 22 GiB.](docs/media/wiztree-preview.png)

*Each block is a folder. On this [demo disk](docs/visual-design.md), Media alone takes up 43% of the space.*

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

[Build from source](https://github.com/R3ckluse/WizTree#readme) · [Packaging](docs/releasing.md) · [Validation](docs/validation.md)

## About this edition

This English fork of [eyotang/WizTree](https://github.com/eyotang/WizTree) translates the app, diagnostics, docs and packages. It still imports CSV files with Chinese headers. This project is independent of Antibody Software's commercial WizTree.

Built with Rust and [GPUI Kit](https://github.com/longbridge/gpui-kit). Interaction design inspired by [DiskTree](https://github.com/huacnlee/gpui-shell-benchs/tree/c0cb9ed9a154cee4ae958a1030630c1855f70f8b/apps/disktree). [MIT license](LICENSE) · Third-party components retain their own licenses.
