# Velvet Pulse Roadmap

## Locked Design Decisions

| Decision | Choice |
| :--- | :--- |
| **Doc Sources & Sync** | Hybrid: Git sparse-checkout of `anomalyco/blood` (`README.md`, `docs/`, `skills/blood/`, `editors/`, `examples/`, `pkg/*/README.md`) + local `blood guide` & `blood map` |
| **Upstream Ref / Channel** | Default tracks installed compiler release tag (e.g. `v0.0.25`); optional switch to `latest/HEAD` |
| **Learning Features** | Fuzzy search, What's New diff after sync, live `.blood` example runner in temp sandbox, bookmarks + progress checklist + personal notes |
| **State Persistence** | Local JSON via `std.json` + `@derive(std.Json)` (`std.sys.write_text` atomic write), unit-tested via `provide { std.sys.MemFs }` |
| **Target Platforms** | Cross-platform Windows native (CLI/TUI/GUI) + WSL2 Ubuntu 22.04 (CLI/TUI/CodeLLDB debugging) |
| **Initial Scaffold** | Pure-`std` workspace pinned to `toolchain: "0.0.25"` (expanded to 5 packages in Milestone 0) |
| **Blueprint Location** | Permanent design suite inside repo under `docs/design/{architecture,workflows,ui-theme,testing}.md` |
| **Theme Package** | Dedicated pure-`std` `pkg/theme` (`vp.theme`, `caps: []`) mirroring `https://blood-lang.org/` (Dark-only) + `--no-color` & ANSI-256 fallback |
| **UI / TUI Layout** | Editorial 2-Pane (`260px` / `28 cols` Left Rail + `#0a0a0a` Reader Canvas) + on-demand Bottom Drawer (Runner/Notes) + Modal Overlays (Fuzzy Search `Ctrl+K`/`/` & What's New Diff) |
| **Sync Policy** | Offline-first & explicit sync (instant cache open + non-blocking crimson banner on empty cache or version drift) |
| **Sandbox Runner** | Smart `TempDir` runner (15s hard timeout, auto-detect `Run` / `Test` / `Check` or transparent `WrappedRun`) |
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
- Added 6 headless Layer 3 `tui.TestApp` tests covering layout, narrow collapse, fuzzy search, bookmark/done/note/runner flow, sync diff modal, and escape-hazard sanitization (`tui_tests.blood`).

### Phase 3 — Learning Companion Polish (Next)
- Extract and run inline `.blood` snippets directly from documentation pages with transparent auto-wrap preview.
- Add richer multiline personal note editor & navigation keyed by stable `doc_id`.
- Extend fuzzy search across `std` and `pkg` signatures.
- Configure WSL2 CodeLLDB debugging (`--dev --symbols`) for `vp.cli` and `vp.tui`.

### Phase 4 — `vp.gui` Native Windows App
Specs: [architecture.md](./docs/design/architecture.md) · [ui-theme.md](./docs/design/ui-theme.md) · [testing.md](./docs/design/testing.md)
- Add `ui` and `ui.app` for native Windows GPU rendering (Direct3D 12 / DirectWrite), isolating WSL2 checks from Vulkan/`wgpu-native`.
- Build desktop Editorial 2-Pane reader sharing `vp.core` and `vp.theme` (`OpenMono`/`IBM Plex Mono` with code ligatures, sharp `0px` geometry, stippled crimson progress bar).
- Verify layout and zero-alloc warm redraws via `ui.Window.headless(.Dark)` and `ui.FakeShell`.
- Add optional Windows PE metadata (`windows: Windows { ... }`) in `apps/gui/package.blood`.
