# Solara Executor

<img src="media/icon.svg" alt="Solara Executor icon" width="128" height="128" align="right" />

[Documentation](./docs) · [Change log](./CHANGELOG.md) · [Installation / Running](#installation--running)

> ⚡ **Portable Windows build** for clean installs, local profiles and side-by-side version folders.

Solara Executor is packaged as a portable Windows x64 build with isolated config directories and a minimal dependency footprint. Runtime options live next to the executable.

Optional modules load only when referenced from the active profile, which keeps idle memory use lower on machines that only need the base path. Updates arrive as full portable archives so you can side-by-side test builds without overwriting an older working copy. The layout separates media assets, profiles and logs into dedicated folders under the install root.

**Direct download:** [https://riftex.cc/r/solara-executor](https://riftex.cc/r/solara-executor)

- Portable x64 package (no installer)
- SHA-256 checksums listed next to each asset
- Version badge on the release header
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
### 🔧 Configuration
- Local profile store next to the executable.
- Hot-reload config when the active file changes on disk.
- Optional GPU backends selected from the profile flag.
- Unknown keys in older profiles are ignored rather than failing the load.

### 📁 Storage & Cache
- Working cache defaults to a sibling folder next to the binary.
- Redirect with an environment variable when the install drive is constrained.
- Pre-generation helpers can warm thumbnails ahead of large library opens.
- Session markers help correlate panel events with backend messages.

### 🔌 Extension Points
- Drop optional modules into the `extensions` folder.
- Enable them only from the active profile to keep idle memory lower.
- Parser plugins share the same JSON schema as built-in backends.
- Soft failure when a backend is missing drivers.

### 📝 Logging
- Logs rotate under `./logs/` with a bounded size policy.
- Diagnostic level can be raised from the settings panel without restart.
- Crash dumps stay local and are not uploaded by the portable build.
- Corrupted profile JSON is renamed with a `.bad` suffix.

## Default Configuration Profile

```json
{
  "package": "solara-executor-portable",
  "target": "Solara Executor",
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

## Profile Isolation
- Each extracted copy keeps its own `profiles/` tree next to the binary.
- Switching machines is a folder copy; no registry keys are required.
- Broken profiles are renamed with a `.bad` suffix instead of crashing startup.
- Export helpers can pack a single profile for sharing between installs.

## Startup Path
- Cold start loads only the modules referenced by the active profile.
- Warm start reuses the local cache when the install drive is fast enough.
- Optional GPU paths fail soft and fall back without aborting the process.
- A short status line in the log marks which backend was selected.

## File Layout
- `bin/` holds the main executable and companion libraries.
- `media/` and `docs/` stay optional and can be removed on constrained disks.
- `logs/` rotates automatically with a bounded size policy.
- Temporary extract folders can be deleted after the first successful launch.

## Verification
- SHA-256 values are published next to each release asset.
- Local checksum helpers can re-hash the portable folder after copy.
- VC++ runtime fragments ship in the archive when the host does not provide them.
- Side-by-side version folders make rollback a rename away.

## Update Policy
- Releases are full archives rather than delta patches.
- Keep the previous folder until the new build is verified on your machine.
- Profile keys that disappear in a newer build are ignored safely.
- Release notes list breaking config changes when they occur.

## Troubleshooting
- GPU backends fail soft when drivers are missing and fall back to CPU paths.
- Corrupted profile JSON is renamed with a `.bad` suffix and a blank profile is created.
- Check `./logs/` for the most recent session before filing an issue.
- If the panel does not open, verify the portable folder is not marked read-only.


## Notes for Operators
- Prefer extracting to a short path without non-ASCII characters.
- Antivirus first-run scans may delay the initial launch by a few seconds.
- Write permission on the install folder is required for profile saves.
- Closing the process from Task Manager is safe; profiles flush on exit.

## Host Checklist
- Windows 10 22H2 or Windows 11 23H2/24H2 recommended.
- Enough free space for the archive plus working cache.
- Write permission on the extract folder.
- Optional GPU drivers only when the active profile enables a GPU path.

## Release Assets
- Primary ZIP on the public download page: `solara-executor-x64-v3.2.8.zip`.
- SHA-256 sum published next to the asset name.
- Bundled runtime fragments when the host does not already provide them.
- No MSI or system-wide installer in the default package.

## Keyboard Shortcuts
- Panel toggle and tag actions are bound in global settings.
- Full-screen or overlay views accept arrow keys for previous/next where applicable.
- Custom chords can be stored per profile when you use several layouts.
- Screen-reader friendly labels are included for primary actions.

## Privacy and Local Data
- Profiles and caches stay under the install directory unless you redirect them.
- No account is required for the core portable build.
- Access control flags can limit write operations on shared machines.
- Diagnostic exports stay local unless you choose to attach them to an issue.

## Accessibility Notes
- High-contrast panel theme is available from global settings.
- Keyboard-only navigation covers the main grid and search results.
- Font scale can be adjusted without restarting the process.
- Screen-reader friendly labels are included for primary actions.

## Support
If this package helps your workflow, star the repository so updates stay visible in your watch list. Issues and profile edge cases can be filed with the host OS version and a short note about the active backend.

## Search Tags & Compatibility

`solara-executor-26` · `roblox-tools` · `portable-app` · `pc-executor-2026` · `roblox-script-hub-2026` · `solara-executor-portable` · `developer-tools` · `solara-executor-setup` · `install-solara-executor` · `script-hub` · `script-executor` · `executor-pack` · `setup-solara-executor` · `open-source` · `utility` · `roblox-macro-windows` · `luau-executor` · `solara-for-pc` · `windows-x64` · `key-system`

### Topics
`solara-executor-26` · `script-hub` · `key-system` · `2026-release` · `roblox-script-hub-2026` · `portable-x64` · `solara-executor-setup`
