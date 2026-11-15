# CLAUDE.md

Mosaic is a Tauri 2 desktop app and a CLI (`mosaic-cli/`) that make contact sheets, screenshots, animated preview reels and animated contact sheets with ffmpeg, ffprobe and MediaInfo. The Rust backend is in `src-tauri/`, the vanilla HTML/CSS/JS frontend in `src/`.

## Commands

- Dev: `pnpm tauri dev`. Bundles: `pnpm tauri build`. Fast frontend check: `pnpm build:web`. CLI: `pnpm dev:cli -- <subcommand> [args]`.
- Run `cargo` from `src-tauri/` or `mosaic-cli/`. There is no `Cargo.toml` at the repo root.
- Tests: `cargo test --features test-api` in `src-tauri/`, and `cargo test` in `mosaic-cli/`. The integration tests need ffmpeg with `drawtext` and `libwebp`, which the default Homebrew bottle does not have. On macOS, install `ffmpeg-full` and prefix the command with `PATH="/opt/homebrew/opt/ffmpeg-full/bin:$PATH"`.
- After a Rust change, these must all be clean. Fix warnings; never silence them:
  - `src-tauri/`: `cargo clippy --all-targets --features test-api,cli -- -D warnings`
  - `src-tauri/`: `cargo clippy -- -D warnings` (the GUI-only build lints differently)
  - `mosaic-cli/`: `cargo clippy --all-targets -- -D warnings`

## Architecture rules

- **Layering.** Pure modules (`drawtext`, `layout`, `header`, `output_path`, `video_info`, `mediainfo`, `install_hint`) have unit tests and start no processes. The output modules (`contact_sheet`, `screenshots`, `preview_reel`, `animated_sheet`) build ffmpeg argv, `ffmpeg.rs` runs the processes, and `commands.rs` holds the Tauri handlers. Put new math or parsing in a pure module, with tests.
- **Animated outputs** use `layout::sample_clip_timestamps`, not `sample_timestamps`, so that each clip has room for `-t clip_len` and no empty mp4 is made near the end of the video.
- **Module visibility.** `lib.rs` makes the pipeline modules `pub` only under `cfg(any(test, feature = "test-api", feature = "cli"))`. Use the same shape for a new module: an unconditional `pub mod` widens the public API of `mosaic_lib`. The `*_test_hook_*` functions are also the CLI's production entry points.
- **Running ffmpeg.** Start each argv with `ffmpeg::base_args()`. Long-running calls go through `run_cancellable`, or Cancel cannot stop them. Probe calls go through `run_capture_with_timeout(…, PROBE_TIMEOUT)`, because a corrupt file can make ffprobe or MediaInfo hang. Each pipeline renders into a `TempDir` and ends with `jobs::move_into_place`, so a failed or canceled run never leaves a partial file at the output path.
- **Cancel.** `JobState::begin()` returns a `JobGuard` that clears the running and cancel flags when it is dropped, also on a panic. The cancel flag clears at the end of a job, not at the start, so a Cancel between two output passes still stops the next pass.
- **drawtext.** Pass all text that comes from the user through `drawtext::escape_drawtext`. It escapes for three parsers in turn: the filtergraph, the option parser and drawtext itself (`'` becomes `\'\''`, `%` becomes `\\%`, `\` becomes `\\\\`). `font_for_ffmpeg` escapes the font path the same way, because a Windows user folder can contain a quote. To test a change, extend `escaped_drawtext_renders_special_characters_literally` in `src-tauri/tests/integration.rs`, which compares pixels with ffmpeg's own render. String-level tests are not sufficient.
- **Output names.** Only the `output_path::*_path` builders make output filenames, including the ` (1)` suffix when a name is taken. An empty `suffix` means no suffix. Only a missing field gets the `DEFAULT_*_SUFFIX` constant, through serde defaults.
- **Finding tools.** `ffmpeg::find_tool` searches more than `PATH`. On macOS it tries `ffmpeg-full` first and then the Homebrew folders, because GUI apps do not get the shell's `PATH`. On Windows it also reads the `PATH` saved in the registry, because a winget install does not reach a running process.
- **ffmpeg features.** ffmpeg builds differ, so a new filter or encoder goes in `ffmpeg::Need` and in the `needs()` of each output that uses it. Each options struct has `validate()`. The GUI and the CLI call it before a run, because a zero column count divides by zero in `compute_sheet_layout`.
- **Install panel.** `install_tools` runs only the plan that `install_hint.rs` builds. The page passes no arguments. On Linux the command is copy-only, because the package managers need root.
- **Defaults.** `defaults.rs` holds the GUI and CLI defaults. For a new default, add it there, add its key to `scripts/sync-defaults.mjs` (which patches `src/index.html`), and extend the tests in `defaults.rs`.
- **Folder scan.** `input_scan.rs` does the folder scan for both the GUI and the CLI. Do not copy that logic.

## Frontend

- `#main-view` and `#settings-view` lie on top of each other. There are no tabs. The Generate checkboxes (`readProduce()`) decide what `onGenerate` runs, not the settings section that is visible.
- During a run, `queue.setLocked(true)` disables row removal, because the backend works on a snapshot of the queue.
- When a tool is missing, CSS dims the controls and `setToolsOk` also sets `inert`, because `pointer-events: none` does not stop keyboard focus or file drops. When only an ffmpeg feature is missing, a warning banner shows instead, because some outputs still work.
- Only `wireEvents()` in `main.js` listens for job progress events.
- Use the color tokens in `src/style.css` (`--bg`, `--panel`, `--accent`, …), never hardcoded colors, so that the dark and light modes stay matched.
- `lib.rs` sets the window title to `Mosaic {version}` at startup. The `title` in `tauri.conf.json` is only the placeholder.

## CLI (`mosaic-cli/`)

- It is a separate Cargo package, not a `[[bin]]` in the Tauri crate, because `tauri build` bundles every `[[bin]]`. It uses `mosaic_lib` through the `cli` feature.
- Config: `~/.mosaic-cli.toml` (or `$MOSAIC_CLI_CONFIG`), created on the first run with all keys commented out. Flags override the config.
- `completions` and `manpage` return before the config load and the tool check, so they work without ffmpeg.

## ffmpeg notes

- `-ss` goes before `-i`, for a fast keyframe seek. The timestamp can drift on files with few keyframes. Discuss before you move it.
- A PNG contact sheet without a header skips the `vstack` step, and the grid file is renamed into place.

## Release and update

- Release with `/release`. `scripts/bump-version.mjs` sets the version in `package.json`, `src-tauri/tauri.conf.json`, both `Cargo.toml` files and both `Cargo.lock` files.
- A `v*` tag starts `release.yml`: macOS universal (signed and notarized), Windows x64 and ARM64 (unsigned), Linux x64, the CLI binaries and `SHA256SUMS`. The release is a draft. Until it is published, `latest.json` does not resolve and the auto-updater cannot see it.
- The updater signing key is at `~/.tauri/mosaic-updater.key` and in the `TAURI_SIGNING_PRIVATE_KEY` secret. If it is lost, installed copies can never update again. Keep a backup.
- A new Tauri plugin needs its permissions in `src-tauri/capabilities/default.json`, or its `invoke` calls fail without an error.
- `bundle.icon` in `tauri.conf.json` must list the icon files. An empty list embeds no icon. To make new icons, run `pnpm tauri icon <source.png>` with a 1024×1024 transparent PNG.

## Site

- The site and the CLI install scripts are in the separate repo `mosaicvideo/mosaicvideo.github.io`, cloned beside this one. Do not add a `site/` folder here.
- The terminal block on the site's landing page is real `mosaic-cli` output. If you change it, run the binary and paste what it prints.

## References

- `docs/` is git-ignored and local only. Do not recreate a file that is missing from it.
- Test videos (HDR10, Dolby Vision, other codecs): https://kodi.wiki/view/Samples
