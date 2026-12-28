# Bloody Hell Docs End-to-End Workflows

Operational flows, sequence diagrams, state transitions, error paths, and safety invariants across all **Bloody Hell Docs** surfaces (CLI, TUI, GUI).

---

## 1. Offline-First Startup & Toolchain Drift Detection

**Goal:** Open immediately (< 100 ms target) using local cache and `state.json`, with zero blocking network calls. Surface a non-blocking crimson alert banner when the mirror is empty or the installed Blood compiler version no longer matches `state.synced_ref`.

```mermaid
sequenceDiagram
    actor User
    participant App as vp.cli / vp.tui / vp.gui
    participant Core as vp.core
    participant Fs as std.sys.Fs
    participant Cli as BloodCli

    User->>App: Launch Bloody Hell Docs
    App->>Core: load_startup_context(cache_dir)
    Core->>Fs: read state.json (if missing -> default_state)
    Core->>Cli: version() -> e.g. "0.0.25"
    Core->>Fs: check mirror/ exists & count cached docs
    alt Mirror missing or empty
        Core-->>App: Status.EmptyCache (suggest sync)
        App-->>User: Render offline guide docs + crimson "SYNC REQUIRED" banner
    else synced_ref != installed tag (when channel is ReleaseTag)
        Core-->>App: Status.VersionDrift { have, want }
        App-->>User: Render cached docs + crimson "DRIFT" banner (S to sync)
    else Mirror healthy & ref matches
        Core-->>App: Status.Ready { doc_count, progress }
        App-->>User: Render Editorial 2-Pane immediately
    end
```

### Error Handling & Invariants

| Condition | Behavior |
| :--- | :--- |
| `state.json` absent | Initialize `default_state("")`; do not fail startup |
| `state.json` corrupt (`std.json.Bad`) | Warn via `callout_warn`, preserve corrupt file as `state.json.bak`, start clean only after explicit confirmation |
| `blood` binary missing on `PATH` | Show local mirror docs (if present) and disable `LocalGuide`, `LocalMap`, and `Sandbox` actions with explicit hint |

---

## 2. Hybrid Sync & What's New Diff

**Goal:** Keep upstream `anomalyco/blood` documentation synchronized in seconds without cloning the multi-million-line compiler tree, and immediately show what changed since the previous sync.

```mermaid
sequenceDiagram
    actor User
    participant App as Frontend (S / sync)
    participant Core as vp.core.sync
    participant Git as Git service
    participant Cli as BloodCli
    participant Fs as std.sys.Fs

    User->>App: Trigger Sync (channel: ReleaseTag | LatestHead)
    App->>Core: sync_docs(cache_dir, channel)
    Core->>Cli: version() -> "v0.0.25"
    Core->>Core: resolve_target_ref(channel, version)
    alt mirror/ does not exist
        Core->>Git: clone_sparse(REPO_URL, mirror_dir, target_ref)
    else mirror/ already exists
        Core->>Git: rev_parse_head(mirror_dir) -> prev_commit
        Core->>Git: fetch_and_checkout(mirror_dir, target_ref)
    end
    Core->>Git: rev_parse_head(mirror_dir) -> next_commit
    opt prev_commit != "" && prev_commit != next_commit
        Core->>Git: diff_name_status(mirror_dir, prev_commit, next_commit)
    end
    Core->>Fs: read UPGRADE.md (if present) -> upgrade_excerpt
    Core->>Fs: write_atomic(state.json, updated_state)
    Core-->>App: SyncReport { changed, upgrade_excerpt, prev, next }
    App-->>User: Open What's New modal (TUI/GUI) or print summary (CLI)
```

### Exact Git Sparse-Checkout Commands (`Git.Live`)

```sh
# Initial clone (blobless, no history bloat, sparse documentation paths only)
git clone --filter=blob:none --no-checkout --sparse \
  https://github.com/anomalyco/blood.git "<mirror_dir>"

# Non-cone sparse patterns to include root README, docs, skills, editors, examples, and pkg READMEs
git -C "<mirror_dir>" sparse-checkout set --no-cone \
  /README.md \
  /docs/ \
  /skills/blood/ \
  /editors/ \
  /examples/ \
  /pkg/*/README.md

# ReleaseTag channel (default, matches installed compiler)
git -C "<mirror_dir>" fetch --depth 1 origin tag "v0.0.25"
git -C "<mirror_dir>" checkout --detach "FETCH_HEAD"

# LatestHead channel (explicit opt-in)
git -C "<mirror_dir>" fetch --depth 1 origin HEAD
git -C "<mirror_dir>" checkout --detach "FETCH_HEAD"

# Diff computation between sync revisions
git -C "<mirror_dir>" diff --name-status "<prev_commit>" "<next_commit>"
```

### Safety Invariants

- The mirror directory is treated as **strictly read-only** outside `Git.Live`.
- Sync only runs on explicit user command (`vp sync` or key `S`), never silently in the background.
- If network fails during fetch, the existing mirror and `state.json` remain untouched (rollback-safe).

---

## 3. Hybrid Indexing & Instant Fuzzy Search

**Goal:** Merge all 3 documentation sources into one normalized catalog with stable `doc_id`s and sub-frame fuzzy search.

```mermaid
flowchart LR
    subgraph Sources["3 Documentation Sources"]
        S1["RepoMirror\n(docs/, skills/blood/, editors/,\nexamples/, pkg/*/README.md)"]
        S2["LocalGuide\n(blood guide list +\nblood guide <topic>)"]
        S3["LocalMap\n(blood map --sig std.*)"]
    end

    NORM["Normalizer\nStable doc_id Assignment:\n- guide/<topic>\n- repo/<relpath>\n- map/<pkg>"]
    PARSE["Markdown & Code Extractor\n(pkg/md -> headings, CodeBlocks,\nSnippetKind classification)"]
    IDX["Unified DocIndex\n(titles, headings, paths, symbols)"]
    FUZZ["pkg/fuzzy Matcher\nField Weights:\ntitle > symbol > heading > path"]
    OUT["Ranked Vec<SearchHit>"]

    S1 --> NORM
    S2 --> NORM
    S3 --> NORM
    NORM --> PARSE
    PARSE --> IDX
    IDX --> FUZZ
    FUZZ --> OUT
```

### Field Weighting & Filter Rules

| Field | Weight Priority | Example |
| :--- | :--- | :--- |
| Document title | Highest (4x) | `"Typed Effects & Errors"` |
| `std` / `pkg` symbol | High (3x) | `"std.sys.Fs.write_atomic"` |
| Section heading | Medium (2x) | `"defer and errdefer"` |
| Relative path / `doc_id` | Base (1x) | `"repo/docs/targets.md"` |

- Category tabs (`ALL`, `GUIDE`, `REPO`, `EXAMPLES`, `MAP`, `BOOKMARKS`) pre-filter the index before fuzzy ranking.
- Re-indexing runs lazily after a sync or toolchain version change; normal startup reads cached metadata when fresh.

---

## 4. Reading & Learning Companion State Lifecycle

**Goal:** Track bookmarks, completion progress, and personal notes safely with atomic persistence.

```mermaid
stateDiagram-v2
    [*] --> Unread
    Unread --> Reading: Open doc (Enter)
    Reading --> Bookmarked: Toggle bookmark (m)
    Bookmarked --> Reading: Toggle bookmark (m)
    Reading --> Completed: Mark done (d)
    Bookmarked --> CompletedAndBookmarked: Mark done (d)
    Completed --> CompletedAndBookmarked: Toggle bookmark (m)
    Completed --> Reading: Unmark done (d)
    CompletedAndBookmarked --> Completed: Toggle bookmark (m)
    CompletedAndBookmarked --> Bookmarked: Unmark done (d)

    state Reading {
        [*] --> NoNote
        NoNote --> HasNote: Save note (n)
        HasNote --> HasNote: Edit note (n)
        HasNote --> NoNote: Delete note
    }
```

### State Invariants (Enforced & Model-Checked via `pkg/verify`)

1. `bookmarks` contains no duplicate `doc_id`s.
2. `completed_ids` contains no duplicate `doc_id`s.
3. `notes` contains at most one `NoteEntry` per `doc_id`; saving an empty/whitespace-only note deletes the entry.
4. `progress = (completed_in_active_catalog * 100) / max(1, total_in_active_catalog)`.
5. Every state mutation persists immediately via `std.sys.Fs.write_atomic(state_path, encoded)`.

---

## 5. Smart Sandbox `.blood` Example Runner

**Goal:** Execute any standalone `.blood` example or fenced Markdown ````blood` code block safely without mutating the mirror or hanging the UI.

```mermaid
flowchart TD
    IN["User presses r / runs `vp run <target>`"]
    CL{"Classify SnippetKind"}

    CL -->|"Contains fn main()"| M_RUN["RunMode.Run\nWrite src/main.blood\nExec: blood run"]
    CL -->|"Contains test \""| M_TEST["RunMode.Test\nWrite src/snippet_tests.blood\nExec: blood test --show-output"]
    CL -->|"Top-level decls only\n(struct/enum/fn/service)"| M_CHK["RunMode.Check\nWrite src/snippet.blood\nExec: blood check"]
    CL -->|"Bare expr/statements"| M_WRAP["RunMode.WrappedRun\nWrap in pub fn main() + dbg/print\nRecord wrapped_preview\nExec: blood run"]

    TEMP["Create TempDir\nstd.test.TempDir.with_prefix(\"vp-run-\")\nWrite minimal package.blood"]
    EXEC["Run with 15s hard timeout\nCapture stdout, stderr, exit_code, duration_ms"]
    CLEAN["defer TempDir.close_quiet(move dir)\nMirror stays strictly read-only"]
    RES["Return RunResult\nRender in Runner Drawer / CLI stdout"]

    IN --> CL
    M_RUN --> TEMP
    M_TEST --> TEMP
    M_CHK --> TEMP
    M_WRAP --> TEMP
    TEMP --> EXEC
    EXEC --> CLEAN
    CLEAN --> RES
```

### Auto-Wrap Transparency

When `SnippetKind.Fragment` is selected, `RunRequest.wrapped_preview` displays the exact generated wrapper before/alongside execution output:

```blood
package.blood: Package { name: "vp.sandbox", version: "0.1.0" }

namespace vp.sandbox
pub fn main() -> u8 {
    provide { std.sys.Host } {
        // --- user snippet begins ---
        <snippet>
        // --- user snippet ends ---
        0
    }
}
```

### Sandbox Safety Rules

- **Hard timeout:** `15_000 ms` default (configurable in CLI via `--timeout-ms`). On timeout, terminate child process and return `RunResult { timed_out: true, .. }`.
- **No mirror writes:** Mirror paths are never compiled in place; sources are always copied into `TempDir`.
- **Honest failures:** Compiler diagnostics, trap messages, and exit codes are displayed verbatim with Blood syntax coloring rather than swallowed.
