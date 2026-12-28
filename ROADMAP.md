# Bloody Hell Docs Roadmap

## Locked Design Decisions

| Decision | Choice |
| :--- | :--- |
| **Doc Sources & Sync** | Hybrid: Git sparse-checkout of `anomalyco/blood` (`README.md`, `docs/`, `skills/blood/`, `editors/`, `examples/`, `pkg/*/README.md`) + local `blood guide` & `blood map` |
| **Upstream Ref / Channel** | Default tracks installed compiler release tag (e.g. `v0.0.25`); optional switch to `latest/HEAD` |
| **Learning Features** | Fuzzy search (docs + `std`/`pkg` symbols), What's New diff after sync, live `.blood` example runner in temp sandbox, bookmarks + progress checklist + multiline personal notes |
| **State Persistence** | Local JSON via `std.json` + `@derive(std.Json)` (`std.sys.write_text` atomic write), unit-tested via `provide { std.sys.MemFs }` |
| **Target Platforms** | Cross-platform Windows native (CLI/TUI/GUI) + WSL2 Ubuntu 22.04 (CLI/TUI/CodeLLDB debugging) |
| **Initial Scaffold** | Pure-`std` workspace pinned to `toolchain: "0.0.25"` (expanded to 5 packages in Milestone 0) |
| **Blueprint Location** | Permanent design suite inside repo under `docs/design/{architecture,workflows,ui-theme,testing}.md` |
| **Theme Package** | Dedicated pure-`std` `pkg/theme` (`vp.theme`, `caps: []`) mirroring `https://blood-lang.org/` (Dark-only) + `--no-color` & ANSI-256 fallback |
| **UI / TUI Layout** | Editorial 2-Pane (`260px` / `28 cols` Left Rail + `#0a0a0a` Reader Canvas) + on-demand Bottom Drawer (Runner/Notes) + Modal Overlays (Fuzzy Search `Ctrl+K`/`/` & What's New Diff) |
| **Sync Policy** | Offline-first & explicit sync (instant cache open + non-blocking crimson banner on empty cache or version drift) |
| **Sandbox Runner** | Smart `TempDir` runner (15s hard timeout, auto-detect `Run` / `Test` / `Check` or transparent `WrappedRun` with inferred `fails`) |
| **Test Strategy** | 4-layer Blood pyramid: (1) `MemFs`/fake layers, (2) `pkg/verify` property & state-machine model checking, (3) `tui.TestApp` / `ui.Window.headless`, (4) `@tag("e2e")` & `@tag("network")` |

## Milestones & Implementation Phases

### Milestone 0 — End-to-End Design Blueprint & `vp.theme` (Completed)
- Authored permanent blueprint suite: [architecture.md](./docs/design/architecture.md), [workflows.md](./docs/design/workflows.md), [ui-theme.md](./docs/design/ui-theme.md), [testing.md](./docs/design/testing.md).
- Added pure-`std` 5th workspace package `pkg/theme` (`vp.theme`, `caps: []`) with exact `blood-lang.org` tokens, `.tk-*` syntax colors, ANSI/256/NoColor rendering, and unit tests.
- Wired `vp.theme` into `vp.cli`, `vp.tui`, and `vp.gui` shells.

### Phase 1 — `vp.core` + `vp.cli` MVP (Completed)
Specs: [architecture.md](./docs/design/architecture.md) · [workflows.md](./docs/design/workflows.md) · [testing.md](./docs/design/testing.md)
- Added first-party packages `fuzzy`, `md`, and `--test verify` (locked in `package.lock`).
- Implemented custom typed-effect services (`Git`, `BloodCli`, `Sandbox`) and `.Live` layers (`services.blood`) plus pure parsers.
- Implemented OS-aware cache paths, `schema_version`, atomic `save_state`, and invariant-preserving bookmark/completed/note helpers (`core.blood`).
- Implemented Markdown heading/code-block extraction, snippet classification, transparent auto-wrap, and `md.to_ansi` rendering (`markdown.blood`).
- Implemented offline-first drift check, sparse-checkout sync, and `UPGRADE.md` excerpt loading (`sync.blood`).
- Implemented hybrid catalog indexing and weighted `pkg/fuzzy` search (`index.blood`).
- Implemented full `vp.cli` MVP (`sync`, `list`, `read`, `search`, `diff`, `run`, `bookmark`, `progress`, `note`, `theme`).
- Added Layer 1 fake-layer unit tests (`core_tests.blood`, `cli_tests.blood`), Layer 2 `pkg/verify` exhaustive model + property tests (`verify_tests.blood`), and Layer 4 `@tag("e2e")` tests (`e2e_tests.blood`).

### Phase 2 — `vp.tui` Interactive Reader (Completed)
Specs: [ui-theme.md](./docs/design/ui-theme.md) · [testing.md](./docs/design/testing.md)
- Added `tui` (`pkg/tui` over zero-C `pkg/terminal`) with workspace `Grant { via: ["tui", "terminal"], caps: [.Env], allow_ffi: true }`.
- Bridged `vp.theme` (`blood-lang.org` palette & `.tk-*` syntax tokens) into `tui.Theme` and style helpers (`palette.blood`).
- Implemented full TUI state machine, reducer, and modal-first key router (`state.blood`).
- Built Editorial 2-Pane reader (`28 cols` Left Rail with tabs + stippled progress bar, wide Reader Canvas, auto-collapse `< 88 cols`), on-demand Bottom Drawer (`RUNNER OUTPUT` / `NOTES`), and `SEARCH` / `WHAT'S NEW` / `HELP` overlays using `v.text_untrusted` throughout (`view.blood`).
- Wired live runtime entrypoint in `apps/tui/src/main.blood` with `--cache-dir` support.
- Added 6 headless Layer 3 `tui.TestApp` tests (`tui_tests.blood`).

### Phase 3 — Learning Companion Polish (Completed)
- Added `SnippetKind.Manifest`, Blood-only runnable block filtering (`is_blood_lang`, `is_runnable_blood_block`, `runnable_blood_blocks`), and `?`-aware `wrap_fragment` `fails { ... }` inference in `vp.core`.
- Added cached `std`/`pkg`/workspace symbol signature index (`parse_map_sigs`, `build_symbol_index` -> `symbols.json`, `search_with_symbols`, `find_line_for_symbol`) across 12 curated targets (`std.*`, `fuzzy`, `md`, `vp.core`, `vp.theme`).
- Upgraded `vp.cli` with `--noted`, `note list`, `run --preview`, runnable-only `--block N`, and `search --reindex` displaying `[symbol]` signature hits.
- Upgraded `vp.tui` with multiline personal note editor (`Enter` newline, `Ctrl+S` save, `Ctrl+D` delete, `* unsaved` badge, tab `6` Notes filter), inline runnable block focus banner with `[`/`]` auto-scroll & `p` preview toggle, and `SYM` symbol fuzzy search jumping directly to signature lines.
- Added WSL2 CodeLLDB debugging configuration (`.vscode/tasks.json`, `.vscode/launch.json`) building `--dev --symbols` binaries into gitignored `build/debug/`.
- Expanded Layer 1, Layer 2 (`verify.property` for `parse_map_sigs`), and Layer 3 (`tui.TestApp`) test coverage.

### Phase 4 — `vp.gui` Native Desktop App (Completed)
Specs: [architecture.md](./docs/design/architecture.md) · [ui-theme.md](./docs/design/ui-theme.md) · [testing.md](./docs/design/testing.md)
- Added `ui` (`allow_ffi: true`, `allow_callbacks: ["blood_ui_live_relayout_cb"]`) and `ui.app` (`allow_ffi: true`) to `apps/gui/package.blood` (18 verified deps locked in `package.lock`) plus Windows PE `VERSIONINFO` metadata (`windows: Windows { ... }`).
- Mapped `vp.theme` (`blood-lang.org` palette, `.tk-*` syntax colors, sharp `0px` geometry, `2px` stamp radius, crimson gradient progress bar) to `ui.Color`, `ui.Font`, and `ui.Style` (`apps/gui/src/palette.blood`).
- Implemented GUI state machine with precomputed zero-alloc display caches and hierarchical `ui.Id` focus helpers (`apps/gui/src/state.blood`).
- Built Editorial 2-Pane desktop reader (`260px` Left Rail with `3px` crimson tab rule + auto-collapse `< 860pt`, Reader Canvas with Blood-only crimson gutter, on-demand Bottom Drawer for Runner Output/Preview & Notes, and Search/Diff/Help modals) using `v.row_at`/`v.col_at` (`apps/gui/src/view.blood`).
- Wired live `ui.app.run` entrypoint with `--cache-dir` & `--help` validation (`apps/gui/src/main.blood`).
- Added Layer 3 headless `ui.Scene` + `ui.FakeShell` + `ui.OutlineText`, zero-alloc warm redraw (`std.perf.heap_allocs()`), `ui.Window.headless(.Dark)`, and Layer 4 `@tag("e2e")` tests (`apps/gui/src/gui_tests.blood`).
- **Verified (Windows Native D3D12 + WSL2 Ubuntu 22.04):** Both platforms pass full 5-package `blood check`, `blood lint` (`0` errors/warnings), `57/57` unit/formal/headless tests (incl. zero-alloc warm redraw), and `6/6` live `@tag("e2e")` tests (`1/1` snapshot test verified on Windows). Windows native `blood build vp.gui.main` and `blood run vp.gui.main -- --help` verified with Windows 11 SDK (`10.0.26100.0` / `10.0.28000.0`) embedding exact PE `VERSIONINFO` (`Bloody Hell Docs`, `0.1.0`); WSL2 `blood build vp.gui.main --dev --symbols` verified (`ELF 64-bit with debug_info`).

---

## Planned Future Phases (v0.2+ — Not Yet Executed)

Design specification drafted in the session plan artifact (`v0_2_plus_plan.md`) — awaiting approval before implementation.

### Phase 4.5 — Legal Hygiene, Test Pyramid Completion & `v0.1.0` Release Prep (Planned)
- Add repository `LICENSE`, `THIRD-PARTY-NOTICES.md` (covering compiled binary distribution notices from Blood `v0.0.25`), and `CHANGELOG.md` for `v0.1.0`.
- Add Layer 4 `@tag("network")` live sparse-checkout smoke test in `pkg/core/src/e2e_tests.blood` against `https://github.com/anomalyco/blood.git` (`v0.0.25`).
- Add `Debug vp.gui (WSL2)` launch & build tasks in `.vscode/launch.json` and `.vscode/tasks.json`.
- Resolve the 2 pre-existing `vp.theme` lint advice notes (`large_copy_struct` on `Metrics`, `bool_param_flag` on `paint_fg_bg`) for strictly `0` `blood lint` findings.

### Phase 5 — `vp.gui` Polish, Async Workers, Rich Syntax & Navigation Parity (`v0.2.0`, Planned)
- Non-blocking Sync & Sandbox Runner via `std.tasks` + `Channel` + `ui.app.Runner` / `cmds.after` timer polling with loading/cancel UI.
- Pure-Blood token-level syntax lexer in `vp.core` (`BloodTokenKind` mapped in `vp.gui` to `vp.theme.SyntaxToken`, preserving `vp.core`'s zero-theme dependency rule) plus richer Markdown block/inline rendering (lists, blockquotes, tables, inline code) while keeping warm redraws zero-alloc.
- Resize & list optimizations (`v.vp()`, `v.col_rev`/`v.list`), programmatic `scroll_to` (using `ui.engine.units(pt)`) for symbol/snippet jumps, keyboard scrolling (`j`/`k`/`PgUp`/`PgDn`), and Copy snippet action.
- Original Bloody Hell Docs Windows `.ico` icon wired via `windows: Windows { icon: ... }` in `apps/gui/package.blood` (no upstream Blood logo reuse).
- GUI regression tests covering layout, UTF-8 boundaries, scroll jumps, and async worker state transitions.

### Phase 6 — CI/CD Matrix & Automated Release Packaging (Planned)
- GitHub Actions CI matrix (`ubuntu-latest` + `windows-latest` with Windows 11 SDK, LLVM/Clang, and SHA-256 verified Blood toolchain) running `blood check`, `blood lint`, unit/formal/headless tests, `@tag("e2e")`, and smoke builds.
- Scheduled weekly `@tag("network")` smoke workflow.
- Tag-triggered `v*` Release workflow packaging `vp-cli`, `vp-tui`, `vp-gui`, `LICENSE`, `THIRD-PARTY-NOTICES.md`, and `SHA256SUMS.txt`.

### Phase 7 — Learning Companion Expansions (Optional Backlog)
- Edit-before-run interactive playground inside the bottom drawer.
- Document Table of Contents (TOC) panel & relative cross-document link navigation (`docs/*.md`).
- `vp export` / `vp import` for backing up or syncing learning state and Markdown notes between Windows and WSL2.
- Guided *Bloodlings*-style progressive exercises verified through `Sandbox`.
