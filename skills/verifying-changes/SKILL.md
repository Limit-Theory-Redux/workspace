---
name: verifying-changes
description: What this project can and cannot check automatically — what CI runs, why the Lua game layer has no automated coverage, and how to state what you actually verified. Use before claiming a change is verified, or writing acceptance criteria on an issue or pull request.
---

# Verifying Changes

Verification here is asymmetric. The Rust engine is gated by CI; the Lua game
layer is not gated at all. Which side a change falls on decides what can
honestly be claimed about it.

## What CI runs

`.github/workflows/ci.yaml` builds on Windows, macOS and Linux, each through
`./build.sh --run-tests`, which adds to the build:

- `cargo clippy --all-targets -- -D warnings` — a warning fails the build
- `cargo test --no-fail-fast`

Separate jobs run `cargo +nightly fmt --check` and a spell check, and the Linux
job fails if a build changed the generated Lua bindings without them being
committed (`engine/lib/phx/script/ffi_gen`, `engine/lib/phx/script/meta`).

So CI guarantees: Rust that compiles on three platforms, passes clippy with no
warnings, is formatted, and keeps its generated bindings in step.

## What CI does not run

Almost no Lua. The test states under `script/States/App/Tests/` are never
invoked by CI or by `build.sh`. They are launched by hand (`cargo run -- <Name>`, see
`build-and-run`) and run inside the game binary, which opens a window — so
they need a display and a working GPU and cannot run on a headless runner as
written. GPU-dependent Rust tests are `#[ignore]`d for the same reason, and
the render-validation suites are run deliberately, by hand (see `rendering`).

The one exception is worth knowing, because it is the template for any further
headless Lua coverage: `engine/lib/nav/` runs Lua kernels under `mlua` with no
engine at all, with `_G` behind a metatable that raises on an undefined global
read or a new global write, so a kernel reaching for an engine global fails its
own test. It checks `Shared/Helpers/SystemPlanner.lua` against a Rust oracle.
`nav` is a workspace member, so plain `cargo test` covers it and CI does run it.

A change confined to `script/` therefore ships with no automated check beyond
the engine still building.

## Saying how you know

Because the Lua side cannot be discharged by CI, say how a claim was reached:

- **Ran it** — name the command and what came back.
- **Read it** — cite `path:line`. For Lua this is the normal case and a
  legitimate answer. It is not a substitute for running when running is
  possible.

Do not write "`<test>` passes" as an acceptance criterion for a Lua test state
unless you ran it and say so. No reviewer can discharge that check, so it
either blocks the change or is waved through, and being waved through teaches
everyone to skip the rest of the list. Prefer a criterion a reader can act on:
what to open, in which state, and what should be true once there.

Cite line numbers for precision, but quote enough of the code that the citation
survives the line moving.

## Checks that need no display

- `cargo clippy --all-targets -- -D warnings` and `cargo test` — the gate CI
  itself applies.
- `cargo +nightly fmt --check`, or `./format.sh` to fix.
- Reading the Lua. It has no build step, so whether a field exists, what a
  binding table holds, or which call sites a function has are all settled by
  grep without launching anything.
