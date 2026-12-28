# Platform support

The table records upstream 0.1.2 results. The English fork needs its own native validation.

| Platform | Directory scan | Upstream checks |
| --- | --- | --- |
| Windows x64 | Batched directory metadata. Experimental MFT for drives or folders with UAC on demand. | Workspace tests and desktop launch passed. |
| macOS, Apple Silicon and Intel | Decode returned attributes from `getattrlistbulk` with a POSIX fallback. | Native tests and DMG checks passed on both architectures. Apple Silicon also passed interaction checks. |
| Ubuntu 24.04+ x64 (DEB) | Buffered `readdir` with `fstatat` relative to a directory handle. | Native tests, Xvfb interactions, packaged execution and WSLg launch passed. |

The platforms share tree construction, queries, progress reporting and the interface. Each backend reads metadata through native APIs. Only Windows displays the MFT option. The scanner skips symbolic links, Windows reparse points and special devices. It counts read errors and keeps a limited sample.

Linux and the POSIX fallback use allocated blocks to estimate disk usage. On macOS, logical size measures the data fork while allocated space includes file forks. Hard links, APFS clones and snapshots or Btrfs reflinks can share blocks. Adding allocations can overstate recoverable space. A live scan cannot guarantee a consistent point-in-time view as files change.

The scanner follows the current user's file permissions, including macOS privacy controls. It relies on no system indexing database and reads no regular file contents for space analysis.
