# Bloody Hell Docs Testing & Verification Strategy

Four-layer, Blood-idiomatic verification pyramid leveraging typed-effect fake layers, built-in formal verification (`pkg/verify`), headless UI testing, and tagged E2E suites.

---

## 1. The 4-Layer Blood Testing Pyramid

```mermaid
flowchart TB
    L4["Layer 4: Tagged E2E Integration\n@tag(\"e2e\") local bare-Git + real blood CLI\n@tag(\"network\") live anomalyco/blood sync"]
    L3["Layer 3: Headless UI & Perf\nPhase 2: tui.TestApp cell-grid assertions\nPhase 4: ui.Window.headless + zero-alloc warm frame"]
    L2["Layer 2: Formal Verification (pkg/verify)\nverify.property (JSON, parser, fuzzy ranking)\nModel<LearningModel, LearningAction> via sp.explore()"]
    L1["Layer 1: Pure Unit & Service Tests (Every Edit)\nMemFs, Env.Test, Clock.Test, Stdio.Capture\nGit.Memory, BloodCli.Fake, Sandbox.Fake"]

    L4 --> L3
    L3 --> L2
    L2 --> L1
```

---

## 2. Layer 1 — Pure Unit & Service Tests (Every Edit)

Fast, zero-I/O, deterministic tests placed in sibling `*_tests.blood` files across every package:

| Package | Test File | Coverage | Layers Used |
| :--- | :--- | :--- | :--- |
| `vp.theme` | `pkg/theme/src/theme_tests.blood` | Hex accuracy vs `blood-lang.org`, ANSI-256 math, `detect_mode` matrix, `NoColor` zero-ESC invariant, `TrueColor`/`Ansi256` SGR sequences, `progress_bar` edge cases | `std.sys.Env.Test` |
| `vp.core` | `pkg/core/src/core_tests.blood` | `LearningState` JSON round-trip, atomic save/load, drift detection, sparse-sync orchestration, diff parsing, Markdown heading/code-block extraction, snippet classification, fuzzy ranking, sandbox command building | `MemFs`, `Env.Test`, `Clock.Test`, `Git.Memory`, `BloodCli.Fake`, `Sandbox.Fake` |
| `vp.cli` | `apps/cli/src/cli_tests.blood` | Argument parsing, flag precedence (`--no-color`/`--ansi256`/`--truecolor`), `NoColor` plain-text output invariant, command routing | `std.sys.Env.Test`, `std.sys.Stdio.Capture` |

### Blood-Specific Testing & Lint Guardrails

- **Keep pure tests cacheable (`Pure` tier):** Never call `str.clear()` inside pure helpers — it calls runtime/atomic-cell ops and demotes reachable tests to `HostEffectful`. Use `std.bytes.Bytes` (`Bytes.clear()` only resets `len = 0`) or bind a fresh `let s: str = ""`.
- **No `unwired_export` in binaries:** Mark test-only helpers inside `apps/*` as `priv fn`; sibling `*_tests.blood` files in the same package and namespace call free `priv fn` directly by short name.
- **No assertless tests:** Every `test` block contains an `assert`, `?`, `fail`, or calls a helper prefixed with `assert*` / `expect*` / `check*` / `verify*`.

---

## 3. Layer 2 — Formal Verification (`pkg/verify`, Phase 1+)

Added via `test_deps: [Dep { name: "verify", source: .Blood }]` in `pkg/core/package.blood`.

### A. Property-Based Tests (`verify.property` with Shrinking)

```blood
test "learning state json round-trip holds for arbitrary states" {
    verify.property(seed: 101, trials: 200) { mut t =>
        let state = draw_learning_state(mut t)
        let encoded = std.json.encode(state)
        let decoded = std.json.decode<LearningState>(encoded) ?? default_state("")
        decoded == state
    }
}
```

Planned property suites:
- **`LearningState` JSON round-trip:** Arbitrary UTF-8 strings, empty/multi bookmarks, notes containing quotes, newlines, and `$` interpolation chars.
- **Markdown code-block extractor totality:** Never traps or panics on malformed/unclosed fences, odd backticks, or multi-byte UTF-8 boundaries.
- **Snippet classifier consistency:** Deterministic `SnippetKind` classification across leading whitespace/comments.
- **Fuzzy ranking stability:** Higher-weight exact title matches never rank below weaker path-only matches.

### B. State-Machine Model Checking (`Model<LearningModel, LearningAction>`)

Models the learning state invariants against all user transitions:

- **Actions:** `Bookmark(id)`, `Unbookmark(id)`, `MarkDone(id)`, `UnmarkDone(id)`, `UpsertNote(id, body)`, `DeleteNote(id)`, `SwitchChannel(ch)`.
- **Checked invariants (`check`):**
  - No duplicate IDs in `bookmarks` or `completed_ids`.
  - At most one `NoteEntry` per `doc_id`; empty bodies are never persisted.
  - `completed_count <= catalog.len()` at all times.
  - Channel transitions never wipe existing bookmarks, progress, or notes.
- Driven via `let sp = verify.spec<LearningModel, State, Action>(model)` and `sp.explore()`.

---

## 4. Layer 3 — Headless UI & Performance Tests (Phases 2 & 4)

### Phase 2 — `vp.tui` (`tui.TestApp`)

- Render the Editorial 2-Pane frame at `120x36` (expanded rail) and `72x24` (auto-collapsed rail `< 88 cols`).
- Feed synthetic keystroke sequences (`/`, query text, `Enter`, `m`, `d`, `n`, `r`, `W`, `Esc`, `q`) and assert exact cell-grid contents, focus transitions, and state mutations.
- Verify untrusted upstream documentation strings flow through `v.text_untrusted` / `terminal.sanitize` with zero raw control-sequence injection.

### Phase 4 — `vp.gui` (`ui.Window.headless(.Dark)` + `ui.FakeShell`)

- Drive draw/event cycles headlessly without a GPU window.
- Verify layout bounds (260px rail, drawer height, modal centering) and theme token fidelity (`#0a0a0a`, `#dc1f3a`, `0px` radius).
- **Zero-alloc warm frame check:** Warm the frame twice, call `invalidate()`, then assert `std.perf.heap_allocs() == before` for steady-state redraws.

---

## 5. Layer 4 — Tagged E2E Integration Tests

| Tag | Scope | Requirements |
| :--- | :--- | :--- |
| `@tag("e2e")` | Offline end-to-end tests: create a local bare-Git fixture in `TempDir`, run `Git.Live` sparse-checkout + `diff_name_status`, invoke real `blood guide`, `blood map`, and `Sandbox.Live` (`Run`, `Test`, `Check`, `WrappedRun`, timeout path) | Offline; requires `git` & `blood` on `PATH` |
| `@tag("network")` | Live smoke sync against `https://github.com/anomalyco/blood.git` verifying sparse paths and tag checkout `v0.0.25` | Internet access; run manually or on scheduled CI |

---

## 6. Verification Command Matrix

| Stage | Command | Expected |
| :--- | :--- | :--- |
| **Inner Loop** (during edits) | `blood test --skip-tag e2e --skip-tag network` | Fast incremental run; `failed=0` |
| **Milestone 0 Gate** (current) | `blood check && blood lint && blood test` | `ok: check`, `0 lint findings`, `failed=0` |
| **Full Offline Finish Gate** (Phases 1+) | `blood check && blood lint && blood test --skip-tag network` | Zero diagnostics, all Layers 1–3 passing |
| **E2E Verification** | `blood test --tag e2e` | Offline Git fixture + real `blood` CLI pass |
| **Live Sync Smoke** | `blood test --tag network` | Live sparse-checkout succeeds |
| **Theme Preview (Visual)** | `blood run vp.cli.main -- theme` | Crimson stamps, hex swatches, `.tk-*` code, stippled bar |
| **NoColor Invariant** | `blood run vp.cli.main -- theme --no-color` | Plain text with zero `0x1b` ESC bytes |
| **WSL2 Parity** | Same checks inside the WSL2 checkout directory (e.g. `/mnt/c/icalfbalino/bloody-hell-velvet-lab`) | Matches Windows pass count identically |
