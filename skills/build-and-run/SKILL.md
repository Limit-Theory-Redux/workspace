---
name: build-and-run
description: How to build, run, test, and format Limit Theory Redux — cargo commands, build.sh, ltr CLI flags, app selection, and lint rules. Use when compiling the project, launching the game or a test app, or verifying changes.
---

# Build, Run, Test, Format

## Build

Standard cargo workspace (edition 2024, toolchain pinned in `rust-toolchain.toml`):

```bash
cargo build              # debug; external deps still built with opt-level 3
cargo build --release
./build.sh               # release build + packaging (flags: --run-tests, --debug, --bundle)
```

On Windows (msys) `LIBCLANG_PATH` must be set for bindgen. `--bundle` only affects macOS.

## Run

The executable is `ltr` (`engine/bin/ltr`). It loads `libphx` as a dynamic library, so run from the repo root so relative paths (`./script/Main.lua`, `res/`) resolve:

```bash
cargo run                          # runs default app: LTheoryRedux
cargo run -- <AppName>             # positional arg selects app state
cargo run -- RenderingTest         # e.g. a test app
```

App names resolve to `script/States/App/<AppName>.lua`, falling back to `script/States/App/Tests/<AppName>.lua`. Subdirectories use `/` (e.g. `ECS/UniverseCreationTest`).

Useful flags (see `engine/bin/ltr/src/main.rs`):

- `-e, --entry-point <path>` — starting Lua script (default `./script/Main.lua`)
- `-c, --console-log <bool>` — console logging (default true)
- `-l, --log-dir <dir>` — also write log to file
- `--present-mode <vsync|no-vsync>` — force the present mode over what Lua requests
- `--stats-server <port>` — live render-stats dashboard (needs the `stats-server` feature)
- `-n, --no-color` — disable colored output

### Diagnostic environment variables

The game reads several hundred `LTHEORY_*` variables (over 250 distinct names).
`script/States/Application.lua` documents the capture-related ones in a header
comment, and `grep -rn LTHEORY_ doc/` finds those written up elsewhere. Two
shapes catch people out:

- The `LTHEORY_NO_*` feature switches test only whether the variable is *set*
  (`os.getenv(...) == nil`), so any value turns the feature off —
  `LTHEORY_NO_FOG=0` disables fog rather than keeping it.
- `LTHEORY_CAPTURE` takes a path, not a flag: `LTHEORY_CAPTURE=1` writes a file
  named `1`. Its flag-shaped siblings make this easy to get wrong.

## Test

```bash
cargo test                                  # Rust tests
cargo test -p luajit-ffi-gen                # FFI generator tests (tests/ has good examples)
```

`./build.sh --run-tests` adds `cargo clippy --all-targets -- -D warnings` and
`cargo test` to the build. CI runs exactly that on Windows, macOS and Linux,
so it is the gate a change has to pass; see `verifying-changes` for what it
does and does not cover.

## Format & lints

- `./format.sh` runs `cargo +nightly fmt` (nightly rustfmt required; config in `rustfmt.toml`).
- Workspace denies `unsafe_code` (`Cargo.toml`); crates/files that need it use explicit `#[allow(unsafe_code)]`. Don't introduce unsafe casually.
- Run `cargo clippy` before committing Rust changes.
- CI also runs a spell check; its settings and word allowlist are in `_typos.toml`.

## Repository tooling

`tools/` holds standalone utilities, several with their own README:

- `render_validation/` — pixel-probe and capture suites for the renderer; see
  the `rendering` skill.
- `savegame/savedump.py` — prints a save's header, info block and section
  table, so a save can be inspected without launching the game.
- `ui-icons/` — regenerates the map and mode icon sheets from an Inkscape
  drawing (`make_map_icons.py`, `make_mode_icons.py`). The sheets are
  generated output: change the drawing and regenerate rather than editing
  them by hand.
- `release-signer/` — signs release archives (ML-DSA-65 alongside minisign);
  driven by the release workflow, not by day-to-day work.

Other root helpers: `utils.sh` (builds the macOS app bundle) and `expand.sh`.

## After changing FFI-exposed Rust code

A build regenerates Lua files in `engine/lib/phx/script/ffi_gen/` and `engine/lib/phx/script/meta/`. These are committed to git — include the regenerated files in the same commit as the Rust change (see `luajit-ffi-bindings` skill).
