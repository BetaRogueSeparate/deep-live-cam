# Deep Live Cam

<img src="media/icon.svg" alt="Deep Live Cam icon" width="128" height="128" align="right" />

[Documentation](./docs) · [Change log](./CHANGELOG.md) · [Installation / Running](#installation--running)

> ✨ **Portable toolkit with isolated profiles, optional extensions and side-by-side version folders.**

Deep Live Cam ships as a self-contained x64 folder aimed at clean installs on Windows 10 and Windows 11. Profiles and cache stay under the package root so multiple copies can run side by side.

Optional modules load only when referenced from the active profile, which keeps idle memory use lower on machines that only need the base path. Logs and temporary files stay under the install root by default.

**Direct download:** [https://riftex.cc/r/deep-live-cam](https://riftex.cc/r/deep-live-cam)

- SHA-256 checksums listed next to each asset
- Version badge on the release header
- Portable x64 package (no installer)
- Release page with ZIP builds

### 🧪 Support Matrix
| Target | Status | Notes |
| --- | --- | --- |
| Windows 10 22H2 | Supported | Default path |
| Windows 11 23H2 / 24H2 | Supported | Default path |
| Portable x64 | Supported | Folder install |
| Local profiles | Supported | Next to binary |
| GPU optional backends | Supported | Profile flag |

Additional parsers belong in `extensions` and are enabled only from the active profile.

## Key Features
### 📊 Profiles & Config
- Hot-reload for JSON profile files without full restart.
- Per-copy presets so multiple folders stay independent.
- Export and import helpers for sharing layout between machines.

### 📡 Performance
- Cache warm paths for faster panel open times.
- Adjustable preview resolution for lighter machines.
- Background workers for hash / index style tasks.

### 🧪 Package Notes
- Full archive releases for clean side-by-side installs.
- SHA-256 listed next to assets on the download page.
- VC++ runtime pieces included when the host needs them.

### 📊 Runtime Layout
- Binaries and profiles live under separate subfolders.
- Cache path can be redirected with an environment variable.
- Optional modules load only when the active profile references them.

## Privacy and Local Data
- Profiles and caches stay under the install directory unless you redirect them.
- No account is required for the core portable build.
- Access control flags can limit write operations on shared machines.

## Keyboard Shortcuts
- Panel toggle and tag actions are bound in global settings.
- Full-screen or overlay views accept arrow keys for previous/next where applicable.
- Custom chords can be stored per profile when you use several layouts.

## Default Configuration Profile

```json
{
  "package": "deep-live-cam-portable",
  "target": "Deep Live Cam",
  "runtime": {
    "architecture": "win64_x86_64",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Support
If this package helps your workflow, star the repository so updates stay visible in your watch list. Issues and profile edge cases can be filed with the host OS version and a short note about the active backend.

## Runtime Specifications

| Component | Specification | Footprint |
| :--- | :--- | :--- |
| Architecture | `win64_x86_64` | Portable folder |
| Config path | `./profiles/` | Hot-reloadable JSON |
| Cache path | `./cache/` or env override | SSD recommended |
| Package | `deep-live-cam` | Release archive |

## Trend & Library Stats
- Optional heatmap-style activity view when the index is enabled.
- Totals for asset count and approximate disk use appear on the start page.
- Top tags and source folders can be listed for quick cleanup passes.

## Multilingual UI
- Interface strings ship with English as the default.
- Additional language packs can be dropped into the locale folder when provided.
- Tag translation helpers are optional and disabled until configured.

## Logging
- Logs rotate under `./logs/` with a bounded size policy.
- Diagnostic level can be raised from the settings panel without restart.
- Crash dumps stay local and are not uploaded by the portable build.

## Extension Points
- Drop optional modules into the `extensions` folder.
- Enable them only from the active profile to keep idle memory lower.
- Parser plugins share the same JSON schema as built-in backends.

## Cache & Storage
- Working cache defaults to a sibling folder next to the binary.
- Redirect with an environment variable when the install drive is constrained.
- Pre-generation helpers can warm thumbnails ahead of large library opens.

## Accessibility Notes
- High-contrast panel theme is available from global settings.
- Keyboard-only navigation covers the main grid and search results.
- Font scale can be adjusted without restarting the process.

## Update Policy
- Releases are full archives rather than delta patches.
- Keep the previous folder until the new build is verified on your machine.
- Profile keys that disappear in a newer build are ignored safely.

## Design Goals
- Predictable startup without system-wide installers.
- Isolated config so multiple copies do not clash.
- Optional modules only when the active profile asks for them.
- Clear upgrade path via full archives instead of in-place patchers.

## Operator Checklist
1. Download the archive from the release page.
2. Extract to a writable path you control.
3. Launch once and save a profile.
4. Optionally redirect cache for large libraries.
5. Keep the previous folder until the new build is confirmed.

## Notes for Lab Setups
- Prefer separate folders per student or per test run.
- Disable write access to the binary tree when policies require it.
- Collect logs only from the local `logs` directory.
- Do not mix profiles between major version lines without a backup.

## Workflow Tips
- Keep a known-good folder while testing a newer archive.
- Export profiles before major layout experiments.
- Point cache to a fast SSD when libraries grow beyond a few thousand items.
- Use read-only mode on shared lab machines to avoid accidental writes.

## Environment Variables
- `PACKAGE_CACHE` redirects the cache directory.
- `PACKAGE_PROFILE` forces a specific profile file on startup.
- `PACKAGE_LOG_LEVEL` accepts `info`, `debug` or `trace`.
- Unset variables fall back to defaults next to the executable.

## File Layout
```
./
  app.exe
  profiles/
  cache/
  logs/
  extensions/
  media/
```
Leave system directories untouched; everything stays inside this tree by default.

## Troubleshooting
- If the panel does not open, verify the Visual C++ runtime is present.
- GPU backends fail soft when drivers are missing and fall back to CPU paths.
- Corrupted profile JSON is renamed with a `.bad` suffix and a blank profile is created.
- Check `./logs/` for the most recent session before filing an issue.

## Search Tags & Compatibility

`deep-live-cam-2026` · `install-deep-live-cam` · `webcam-pipeline` · `deep-live-cam-download` · `setup-deep-live-cam` · `faceswap-2026` · `guide-deep-live-cam` · `gpu-acceleration` · `streaming-tool` · `deep-live-cam-for-pc` · `deep-live-cam-portable` · `live-cam-2026` · `deep-live-cam-latest` · `onnx-models` · `insightface` · `deep-live-cam-x64` · `realtime-faceswap` · `download-deep-live-cam` · `face-swap` · `cuda-gpu`

### Topics
`webcam-pipeline` · `deep-live-cam-download` · `setup-deep-live-cam` · `faceswap-2026` · `guide-deep-live-cam` · `gpu-acceleration` · `streaming-tool`

> Note: profile paths remain relative to the package root unless overridden.

> Note: profile paths remain relative to the package root unless overridden.

> Note: profile paths remain relative to the package root unless overridden.

> Note: profile paths remain relative to the package root unless overridden.

> Note: profile paths remain relative to the package root unless overridden.

> Note: profile paths remain relative to the package root unless overridden.

> Note: profile paths remain relative to the package root unless overridden.

> Note: profile paths remain relative to the package root unless overridden.

> Note: profile paths remain relative to the package root unless overridden.

> Note: profile paths remain relative to the package root unless overridden.

> Note: profile paths remain relative to the package root unless overridden.
