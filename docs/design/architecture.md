# Bloody Hell Docs Architecture

End-to-end architecture specification for **Bloody Hell Docs** (`bloody-hell-velvet-lab`), a personal cross-platform (Windows native + WSL2 Ubuntu 22.04) CLI, TUI, and GUI documentation browser and learning companion for the [Blood](https://blood-lang.org/) programming language.

Pinned toolchain: Blood `v0.0.25`.

---

## 1. Workspace Topology & Dependency Rules

```mermaid
flowchart TB
    subgraph Apps["Presentation Layer (Thin Adapters)"]
        CLI["apps/cli (vp.cli)\nSubcommands & ANSI Output"]
        TUI["apps/tui (vp.tui)\nPhase 2: pkg/tui 2-Pane Reader"]
        GUI["apps/gui (vp.gui)\nPhase 4: pkg/ui + ui.app D3D12"]
    end

    subgraph Shared["Pure-Blood Shared Packages"]
        THEME["pkg/theme (vp.theme)\nblood-lang.org Tokens, .tk-* Syntax,\nANSI/256/NoColor, Metrics (caps: [])"]
        CORE["pkg/core (vp.core)\nSync, Index, Fuzzy Search, Diff,\nMarkdown AST, State JSON, Runner"]
    end

    subgraph Effects["Blood Typed Effects (needs / provide)"]
        FS["std.sys.Fs / MemFs"]
        ENV["std.sys.Env / Env.Test"]
        CLK["std.sys.Clock / Clock.Test"]
        PROC["Custom Services:\nGit, BloodCli, Sandbox\n(.Live vs .Memory / .Fake)"]
    end

    subgraph External["Host Storage & Toolchains (Outside Git)"]
        CACHE["User Cache\n%LOCALAPPDATA%\\bloody-hell-docs\\\n~/.cache/bloody-hell-docs/"]
        MIRROR["Git Sparse Mirror\nanomalyco/blood (v0.0.25 / HEAD)"]
        BLOOD["Local blood CLI\n(guide, map, check, test, run)"]
    end

    CLI --> THEME
    CLI --> CORE
    TUI --> THEME
    TUI --> CORE
    GUI --> THEME
    GUI --> CORE

    THEME -. "needs { Env } (detect_mode)" .-> ENV
    CORE --> FS
    CORE --> ENV
    CORE --> CLK
    CORE --> PROC

    FS --> CACHE
    PROC --> MIRROR
    PROC --> BLOOD
```

### Hard Dependency Rules

1. **`vp.theme` has zero workspace dependencies (`caps: []`).** Pure-`std` tokens, color fallback math, layout metrics, and ANSI rendering primitives. It never imports or calls `vp.core`.
2. **`vp.core` has zero UI or theme dependencies.** Domain models, service interfaces, sync/indexing logic, search, diff, Markdown parsing, JSON state persistence, and sandbox orchestration live strictly in `vp.core`.
3. **`apps/cli`, `apps/tui`, and `apps/gui` are thin presentation adapters.** Each wires `provide { ... }` at its `main()` root, routes user actions into `vp.core`, and renders using `vp.theme`.
4. **No duplicate business logic in frontends.** Filtering, ranking, drift detection, state mutation, and runner classification belong exclusively in `vp.core`.

---

## 2. Blood Typed Effects & Custom Services (`vp.core`)

Following `blood guide naming` (no `*Service` stutter; `.Live` for production OS/process layers, `.Memory`/`.Fake` for in-memory test doubles) and `blood guide effects` (`needs`/`fails` after `-> ReturnType`):

```blood
namespace vp.core

@derive(Copy, Eq, Show)
pub struct ProcessFailure {
    pub code: i32
    pub message: str
}

/// Sparse-checkout Git operations against the local anomalyco/blood mirror.
pub service Git default Git.Live {
    fn clone_sparse(repo_url: str, dest: str, ref_name: str) -> () needs { std.sys.Process, std.sys.Fs } fails { std.sys.IoError, ProcessFailure }
    fn fetch_and_checkout(mirror_dir: str, ref_name: str) -> () needs { std.sys.Process } fails { std.sys.IoError, ProcessFailure }
    fn rev_parse_head(mirror_dir: str) -> str needs { std.sys.Process } fails { std.sys.IoError, ProcessFailure }
    fn diff_name_status(mirror_dir: str, prev_commit: str, next_commit: str) -> Vec<DiffEntry> needs { std.sys.Process } fails { std.sys.IoError, ProcessFailure }
}

/// Local Blood toolchain inspection (offline docs and signatures).
pub service BloodCli default BloodCli.Live {
    fn version() -> str needs { std.sys.Process } fails { std.sys.IoError, ProcessFailure }
    fn guide_list() -> Vec<str> needs { std.sys.Process } fails { std.sys.IoError, ProcessFailure }
    fn guide_topic(topic: str) -> str needs { std.sys.Process } fails { std.sys.IoError, ProcessFailure }
    fn map_sigs(target: str) -> str needs { std.sys.Process } fails { std.sys.IoError, ProcessFailure }
}

/// Isolated execution of documentation snippets and example files inside TempDir.
pub service Sandbox default Sandbox.Live {
    fn run_code(req: RunRequest) -> RunResult needs { std.sys.Fs, std.sys.Process, std.sys.Clock } fails { std.sys.IoError, ProcessFailure }
    fn test_code(req: RunRequest) -> RunResult needs { std.sys.Fs, std.sys.Process, std.sys.Clock } fails { std.sys.IoError, ProcessFailure }
    fn check_code(req: RunRequest) -> RunResult needs { std.sys.Fs, std.sys.Process, std.sys.Clock } fails { std.sys.IoError, ProcessFailure }
}
```

### Planned Test Layers

| Service | Production Layer | Test Layer | Purpose |
| :--- | :--- | :--- | :--- |
| `Git` | `Git.Live` | `Git.Memory` | Deterministic sparse-mirror simulation, tags, commits, and diff lists without spawning `git` |
| `BloodCli` | `BloodCli.Live` | `BloodCli.Fake` | Canned `blood --version`, `blood guide` topics, and `blood map --sig` output |
| `Sandbox` | `Sandbox.Live` | `Sandbox.Fake` | Predictable stdout/stderr/exit/timeout responses without invoking Clang/LLVM |
| `std.sys.Fs` | `std.sys.Host` | `std.sys.MemFs` | In-memory persistence for `state.json` and mirror scanning |
| `std.sys.Env` | `std.sys.Host` | `std.sys.Env.Test` | Deterministic `NO_COLOR`, `COLORTERM`, `TERM`, `LOCALAPPDATA`, `XDG_CACHE_HOME` tests |
| `std.sys.Clock` | `std.sys.Host` | `std.sys.Clock.Test` | Sync timestamps and runner duration measurement |

> **Layer design note:** In Blood `v0.0.25`, `main()` auto-wires only stateless, infallible default layers; test blocks provide fake layers explicitly inside `provide { ... } { ... }`. Service ops in Phase 1 should avoid leaking `std.sys.Process` into callers where `.Memory`/`.Fake` layers are swapped in pure tests (either keep OS `needs` on the `.Live` layer body via `std.sys.Process` bound at the root or use a narrow wrapper).

---

## 3. Capability (`caps`) & Dependency Matrix

| Package | Path | Phase 0 (Current) `caps` | Target `caps` (Phases 1–4) | First-Party `.Blood` Deps (Planned) |
| :--- | :--- | :--- | :--- | :--- |
| `vp.theme` | `pkg/theme` | `[]` | `[]` (pure `std`; `Env` is caller-passed in `detect_mode`) | None |
| `vp.core` | `pkg/core` | (unrestricted scaffold) | Explicit caller `needs` only; `test_deps: verify` | Phase 1: `md`, `fuzzy`; `test_deps`: `verify` |
| `vp.cli` | `apps/cli` | (unrestricted scaffold) | `[.Fs, .Process, .Env, .Stdio, .Clock]` | Uses `vp.core`, `vp.theme` |
| `vp.tui` | `apps/tui` | (unrestricted scaffold) | `[.Fs, .Process, .Env, .Stdio, .Tty, .Clock]` | Phase 2: `tui` (`pkg/tui` over zero-C `pkg/terminal`) |
| `vp.gui` | `apps/gui` | (unrestricted scaffold) | `[.Fs, .Process, .Env, .Stdio, .Clock]` + FFI grants | Phase 4: `ui` (`allow_ffi: true`, `allow_callbacks: ["blood_ui_live_relayout_cb"]`), `ui.app` (`allow_ffi: true`) |

### Planned `package.blood` / `workspace.blood` Grants

- Run `blood pkg add <name>` per phase so exact required `Grant` blocks are emitted for `workspace.blood` and pinned in `package.lock`.
- Never place `allow_ffi: true` on `vp.theme`, `vp.core`, `vp.cli`, or `vp.tui`.
- Only `apps/gui` receives GUI FFI & callback grants in Phase 4:
  - `Dep { name: "ui", source: .Blood, allow_ffi: true, allow_callbacks: ["blood_ui_live_relayout_cb"] }`
  - `Dep { name: "ui.app", source: .Blood, allow_ffi: true }`

---

## 4. Planned Domain & Storage Schemas (`vp.core`)

```blood
namespace vp.core

@derive(Copy, Eq)
pub enum SyncChannel {
    ReleaseTag
    LatestHead
}

@derive(Copy, Eq)
pub enum DocSource {
    RepoMirror
    LocalGuide
    LocalMap
}

@derive(Copy, Eq)
pub enum DocCategory {
    GettingStarted
    Guide
    Feature
    Skill
    Editor
    Example
    PackageReadme
    StdSignature
}

@derive(Eq)
pub struct DocEntry {
    pub id: str              // Stable key: "guide/effects", "repo/docs/targets.md", "map/std.text"
    pub title: str
    pub path: str            // Mirror-relative path or virtual CLI id
    pub category: DocCategory
    pub source: DocSource
    pub summary: str
}

@derive(Eq)
pub struct Heading {
    pub level: u8            // 1..=6
    pub text: str
    pub anchor: str
    pub line: u64
}

@derive(Copy, Eq)
pub enum SnippetKind {
    ProgramMain              // Contains `pub fn main(` or `fn main(`
    TestSuite                // Contains `test "`
    Declarations             // Top-level struct/enum/fn/service without main/test
    Fragment                 // Bare expression or statement block needing auto-wrap
}

@derive(Eq)
pub struct CodeBlock {
    pub index: u64
    pub lang: str            // "blood", "sh", "powershell", etc.
    pub source: str
    pub start_line: u64
    pub kind: SnippetKind
}

@derive(Eq)
pub struct DocDocument {
    pub entry: DocEntry
    pub markdown: str
    pub headings: Vec<Heading>
    pub code_blocks: Vec<CodeBlock>
}

@derive(Copy, Eq)
pub enum DiffStatus {
    Added
    Modified
    Deleted
    Renamed
}

@derive(Eq)
pub struct DiffEntry {
    pub status: DiffStatus
    pub path: str
    pub doc_id: str
}

@derive(Eq)
pub struct SyncReport {
    pub channel: SyncChannel
    pub target_ref: str
    pub prev_commit: str
    pub next_commit: str
    pub changed: Vec<DiffEntry>
    pub upgrade_excerpt: str
    pub synced_at_unix: i64
}

@derive(Eq)
pub struct SearchHit {
    pub doc_id: str
    pub title: str
    pub match_field: str     // "title", "heading", "path", "symbol"
    pub snippet: str
    pub score: i64
}

@derive(Copy, Eq)
pub enum RunMode {
    Run
    Test
    Check
    WrappedRun
}

@derive(Eq)
pub struct RunRequest {
    pub source: str
    pub mode: RunMode
    pub wrapped_preview: str // Populated when mode is WrappedRun
    pub timeout_ms: u64      // Default: 15_000
}

@derive(Eq)
pub struct RunResult {
    pub mode: RunMode
    pub exit_code: i32
    pub stdout: str
    pub stderr: str
    pub duration_ms: u64
    pub timed_out: bool
}

@derive(std.Json, Eq)
pub struct NoteEntry {
    pub doc_id: str
    pub body: str
    pub updated_at_unix: i64 = 0
}

@derive(std.Json, Eq)
pub struct LearningState {
    pub schema_version: u64 = 1
    pub channel: str = "release-tag"
    pub synced_ref: str = ""
    pub synced_commit: str = ""
    pub bookmarks: Vec<str>
    pub completed_ids: Vec<str>
    pub notes: Vec<NoteEntry>
}
```

### Atomic Persistence & Cache Paths

- **Atomic writes:** Phase 1 updates `save_state` to use `std.sys.Fs.write_atomic` (temp file + rename) so sudden crashes never corrupt `state.json`.
- **Schema evolution:** `schema_version` enables explicit migration guards when future fields are added.
- **OS-aware cache directory** resolved via `std.os.target()`:
  - **Windows:** `%LOCALAPPDATA%\bloody-hell-docs\` (`mirror\`, `state.json`, `index-cache.json`)
  - **Linux / WSL2:** `$XDG_CACHE_HOME/bloody-hell-docs/` or `$HOME/.cache/bloody-hell-docs/` (`mirror/`, `state.json`, `index-cache.json`)
- **Zero repo pollution:** Upstream mirror files and personal state never live inside `bloody-hell-velvet-lab`.

---

## 5. Cross-Platform Guardrails (Windows Native + WSL2 Ubuntu 22.04)

| Phase | Windows Native | WSL2 Ubuntu 22.04 |
| :--- | :--- | :--- |
| **Phase 0–3** (`vp.core`, `vp.theme`, `vp.cli`, `vp.tui`, pure `vp.gui` shell) | Full `blood check`, `lint`, `test`, `run` | Full `blood check`, `lint`, `test`, `run` + CodeLLDB `--dev --symbols` debugging |
| **Phase 4** (`vp.gui` adds `pkg/ui` + `ui.app`) | Direct3D 12 + DirectWrite native desktop window (`windows: Windows { ... }` PE metadata) | `pkg/ui` requires Vulkan + `wgpu-native` on Linux; run targeted `blood check` / `blood test` on `vp.core vp.theme vp.cli vp.tui`, keeping `vp.gui` isolated behind its own manifest and optional Vulkan toolchain |

### CodeLLDB Debugging Note (Phase 3)

- Blood's `--symbols` flag is supported on Linux x86_64 and macOS arm64, not native Windows.
- Therefore, interactive breakpoint debugging for `vp.cli` and `vp.tui` runs inside **WSL2 Ubuntu 22.04** using Remote-WSL and CodeLLDB (`blood build vp.cli.main --dev --symbols`).

---

## Cross-Links

- Workflows & sequences: [workflows.md](./workflows.md)
- Visual design system & wireframes: [ui-theme.md](./ui-theme.md)
- 4-layer testing & verification pyramid: [testing.md](./testing.md)
