# AI Skills for Limit Theory Redux

Skills for AI coding assistants working on this repository. Each skill is a folder containing a `SKILL.md` with `name` and `description` frontmatter (standard Agent Skills format). Read `project-overview` first to orient.

| Skill | Use when |
|-------|----------|
| [project-overview](project-overview/SKILL.md) | Orienting in the codebase: workspace layout, Rust↔Lua architecture, doc index. |
| [build-and-run](build-and-run/SKILL.md) | Building, launching the game or test apps, running tests, formatting, lint rules. |
| [verifying-changes](verifying-changes/SKILL.md) | Claiming a change is verified, or writing acceptance criteria: what CI covers and what it cannot. |
| [luajit-ffi-bindings](luajit-ffi-bindings/SKILL.md) | Exposing/changing Rust APIs callable from Lua; regenerating `ffi_gen`/`meta` files. |
| [lua-scripting](lua-scripting/SKILL.md) | Writing game-side Lua: boot flow, directory roles, app states, conventions. |
| [ecs](ecs/SKILL.md) | Adding gameplay entities, components, or systems in `script/Modules/`. |
| [rendering](rendering/SKILL.md) | Working on `engine/lib/phx/src/render/`, incl. the multithreaded render thread. |
| [lua-workers](lua-workers/SKILL.md) | Offloading Lua computation to background threads via TaskQueue/Payload. |
| [hmgui](hmgui/SKILL.md) | Building in-game UI with HmGui and the Pages/Views/Components UI Router. |
| [coding-standards](coding-standards/SKILL.md) | Writing or reviewing any code here: what a comment may describe, and writing for the project as it evolves. |
| [contribution-workflow](contribution-workflow/SKILL.md) | Before starting a change, and when opening issues or PRs: Discord go, issue, labels, project board, templates. |
| [github-pr-review-followup](github-pr-review-followup/SKILL.md) | Acting on PR review comments: fetching threads, replying, and keeping stacked PRs and cited SHAs valid. |
| [documentation](documentation/SKILL.md) | Any change that alters behaviour, APIs, settings, keys or tools: which docs to update in the same PR. |
| [ltheory-project](ltheory-project/SKILL.md) | Changing the Rust and Lua project through its external workspace. |
| [project-context](project-context/SKILL.md) | Working in a project whose agent instructions and skills live outside its own repository. |
| [workspace-usage](workspace-usage/SKILL.md) | Setting up, operating or repairing the external workspace itself. |
