# Interface design

The interface draws on [ftop](https://github.com/Nongfsq/ftop) for information hierarchy, consistent icons and lightweight controls. It follows Apple design principles for immediate feedback, spatial consistency and restrained motion. Rust and GPUI Kit render the interface natively. The project reuses no Swift code or assets from ftop.

- Reserve the toolbar for location, scanning and common actions. Use equal groups, matching circular icons and separate values and units in the summary.
- Use consistent backgrounds, corner radii and spacing across the tree, treemap and details. Collapsed filters show the active count.
- Use segmented controls for exclusive views, underlines for detail tabs, tinted icons for independent toggles and checkboxes for review marks.
- Retain pressed states, keyboard navigation and focus indicators. Redirect tab movement from its current position with damping to avoid bounce. Respect reduced motion settings and allow users to disable animations in treemap settings.
- Share layouts and semantic colors between light and dark themes. Clear old results at the start of each scan. Scans require no database or decorative animations.

## Capture the native interface

For a private demo capture, use the built-in snapshot without passing a real directory. The following example uses a POSIX shell and a separate state directory.

```sh
export WIZTREE_SMOKE_OUTPUT="$(mktemp -d)"
export WIZTREE_STATE_DIR="$(mktemp -d)"
cargo run --locked -p wiztree-desktop --features appearance-smoke -- --smoke-appearance --readme-preview
```

The feature is opt-in. The app renders fixed, fictional files and drive capacities in memory. The README chart illustrates the same data. To check a real folder instead, use a separate output directory, omit `--readme-preview` and pass the sample folder as a positional argument. Keep real paths out of public images.

Upstream checked light and dark themes, expanded filters, file types, review and a 1060-pixel-wide window on Windows. Verify the English layout on each target platform.
