# Rove Explorer

Read and follow the shared rules in [../../dotfiles/AGENTS.md](../../dotfiles/AGENTS.md) first (git, release builds, version bumps, installers, debug builds). This file only has what is specific to this project.

## Release builds

- Version scheme: single integer (`vN`, stored as `N.0.0`). Version files: `package.json`,
  `src-tauri/tauri.conf.json`, `src-tauri/Cargo.toml` and the `rove-explorer` entry in
  `src-tauri/Cargo.lock`.
- After every release build, start the new exe, even if it wasn't running before.
- The exe is `src-tauri/target/release/rove-explorer.exe`.
