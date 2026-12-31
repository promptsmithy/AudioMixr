# Working on AudioMixr

## Build and run

On Windows, with [Rust](https://rustup.rs) installed:

    cargo run --release

On anything else, `cargo run` opens the window with pretend apps.

From a Mac with `mingw-w64` installed, as used for releases:

    ./build-windows.sh

## Before you send a change

    cargo fmt
    cargo clippy
    cargo test

GitHub runs these for every pull request too, and looks for leaked secrets.
`cargo test -- --ignored` also tries a real update, which needs the internet.

To see what the window looks like, set `AUDIOMIXR_SCREENSHOTS` to an existing folder
before `cargo test`, and the tests save pictures there. `readme-window.png` and
`readme-channels.png` are the ones in `docs`.

AudioMixr is meant to stay small. Please don't add anything that keeps running while
nothing happens, or that goes online without being asked to.

## Code

| File | What it does |
|---|---|
| `src/main.rs` | Starts everything |
| `src/model.rs` | Channels, saved app choices, settings file |
| `src/engine.rs` | Decides what to change so Windows matches the settings |
| `src/worker.rs` | Background thread that runs the engine |
| `src/windows_audio.rs` | The Windows sound calls |
| `src/app_info.rs` | App names and icons from Windows |
| `src/meters.rs` | The lines that move with each app's sound |
| `src/activity.rs` | The optional log of how busy AudioMixr is |
| `src/shortcut.rs` | Key combinations that mute a channel |
| `src/ui.rs` | What is in the window |
| `src/theme.rs` | Colours, fonts and symbols |
| `src/app.rs` | Closing to the tray, quitting, restarting |
| `src/window.rs` | A plain window that draws only when something changed |
| `src/raster.rs` | Draws the window without a graphics driver, to save memory |
| `src/desktop_windows.rs` | Tray icon, starting with Windows, shortcut keys, single running copy |
| `src/updater.rs` | Installs new versions from GitHub |
| `src/demo_audio.rs`, `src/desktop_demo.rs` | Stand-ins for other systems and tests |
| `build.rs`, `assets/icon.ico` | The icon of `AudioMixr.exe` |

Settings are in `%APPDATA%\AudioMixr\config.json`.

## Release

1. Raise the version in `Cargo.toml`, run `./build-windows.sh`, and push.
2. Attach both files from `dist` to a **draft** release tagged like `v1.2.3`.
3. Run the *Publish* workflow with that tag. It opens the exe on a real Windows machine, and
   publishes the same files only if that works.
4. Wait until
   [latest.json](https://github.com/promptsmithy/AudioMixr/releases/latest/download/latest.json)
   shows the new version. This can take a few minutes, and "Check for updates" doesn't find
   it before then.
