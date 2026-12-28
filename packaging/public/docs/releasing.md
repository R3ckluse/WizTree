# Packaging and installation

## Build packages

The packaging script copies only approved files into the public source tree. It includes the build tools and lockfile. It excludes local settings, Git history, test output, reverse-engineering material and development diagnostics. Other files in the working directory stay in place.

```sh
python3 tools/build_release.py
python3 tools/package_release.py --source --platform windows --binary-dir target/distributable/x86_64-pc-windows-msvc/release
```

Build macOS and Linux packages on their respective platforms. The macOS script prints a neutral temporary build directory to keep the Metal compiler from recording developer paths. Replace `<build-output>` with the directory from your native build.

```sh
python3 tools/package_release.py --platform macos --arch arm64 --binary-dir <build-output>
python3 tools/package_release.py --platform linux --arch x86_64 --binary-dir <build-output>
```

Use `--arch x86_64` for Intel Macs. The workflow builds separate binaries for Windows, Linux, Intel Macs and Apple Silicon. Each package must use binaries built for its target.

## Install on macOS

Open the DMG and drag `WizTree.app` to the Applications shortcut. Launch the app from Launchpad or Finder.

The bundle includes Info.plist, an icon, documentation and required third-party licenses. A Mac build host generates the ICNS file and verifies the signature and disk image. Windows alone cannot validate a macOS package.

## Sign and notarize macOS builds

The default build uses an ad hoc signature and has no Apple notarization. For distribution, set `MACOS_SIGNING_IDENTITY` to a suitable Developer ID identity on the Mac. Avoid accidentally signing with an employer's certificate. After storing notarization credentials in Keychain, set `MACOS_NOTARY_PROFILE` to submit the image, staple the ticket and validate it. Keep certificates, passwords and account data out of source control.

Notarization requires network access and a developer account. Only claim notarization or Gatekeeper acceptance after verification. See Apple's guides to [packaging Mac software](https://developer.apple.com/documentation/xcode/packaging-mac-software-for-distribution) and [notarization](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution).

## First launch on macOS

After copying the app to Applications, open it from Launchpad. If macOS cannot verify the developer, check the source and SHA-256 checksum first. If you trust that copy, follow [Apple's guidance](https://support.apple.com/en-us/102445) and choose **Open Anyway** for this app in **System Settings > Privacy & Security**.

Alternatively, after verifying the download, remove the quarantine attribute for this app alone.

```sh
xattr -dr com.apple.quarantine "/Applications/WizTree.app"
```

Reopen the app from Launchpad. This command neither signs nor notarizes the app. Leave system-wide security checks enabled.

## Privacy and licensing

Builds remap source paths and distribution packages omit debug symbols. ZIP archives strip build host ownership and original timestamps. Packaging stops if checks find developer paths, the developer's user name, internal addresses, credential markers or private directories. Do not zip the entire working tree.

Keep the third-party inventory and licenses in the package. Copyright holders appear in license notices for attribution. Their inclusion implies no affiliation. Components without a separate license file and MPL components include the original source archive and download location.

Use `SHA256SUMS.txt` to check transfer integrity. A checksum does not authenticate the publisher. The **Build distribution packages** workflow normally creates CI artifacts only. To publish from `main`, wait for **Rust checks** to pass on that commit and select **Publish the verified English release** when starting the packaging workflow. The release job checks the commit, package reports and checksums for all four targets before publishing.

## Verify packages

Run `tools/verify_package.py` with the same `--platform`, `--arch`, `--binary-dir` and `--out` values used for packaging.

- On Windows, check the ZIP executable and embedded icon.
- On Ubuntu, extract the DEB and check installation paths, dependencies, desktop entry, icons and binary. Test installation with APT, reinstallation with dpkg and removal with APT in a disposable Ubuntu container.
- On macOS, mount the DMG read-only and check the bundle structure, architecture, signature and Applications shortcut.

Desktop packages omit the development CLI. The verification report identifies the CLI from the same native build as the tool used to test scan totals, CSV output, single and multiple workers and missing directories. Record package, desktop interaction and first-scan performance results separately.

## Install or remove on Ubuntu

The native DEB targets Ubuntu 24.04 or later on x86_64. The package manager handles runtime dependencies and desktop integration.

```sh
sudo apt install ./WizTree-0.1.3-ubuntu-amd64.deb
```

Open WizTree from the applications menu or run `wiztree`. To upgrade, use the same install command with the new file name. To uninstall, run the following command.

```sh
sudo apt remove wiztree
```

Removal leaves personal settings and exports in place. Other Linux distributions can build from source. The Ubuntu test results apply only to the configurations tested.

## Icons and command-line tools

All three platforms use the same treemap icon in the desktop app. The Windows executable embeds a multi-size ICO and neutral version information. macOS uses ICNS. Ubuntu installs hicolor icons and a matching desktop ID for Wayland application grouping.

The desktop app links directly to `disk-core` and scans on background threads in the same process. The separate `disk-scan` executable is for development, scripting and CI.

## Windows administrator access and MFT scans

The app starts with standard privileges by default. Choose **MFT** and select **Scan**. WizTree checks that the target is a local NTFS directory. When it needs volume access, Windows prompts through UAC. The scan starts in a new window marked **Administrator**. The original window stays open. Canceling UAC preserves previous results and prevents duplicate scans.

MFT mode supports a drive or selected folder. A folder scan reads the volume metadata before filtering the subtree, so a small folder may scan faster in **Directory** mode. **Auto** and **Directory** can run without elevation. WizTree reports the reason if it falls back from MFT.

The standard Windows backend uses `FILE_FULL_DIR_INFO` to skip unused file IDs and DOS short names. [Microsoft's structure documentation](https://learn.microsoft.com/en-us/windows/win32/api/winbase/ns-winbase-file_full_dir_info) explains the metadata difference.

The latest local scan writes version, target directory, privileges, mode and stage timings to `last-scan.json` in the user configuration directory. The app keeps this diagnostic file local and does not use it as a results database. Compare privileges, actual backend, file counts and cache state when evaluating performance.
