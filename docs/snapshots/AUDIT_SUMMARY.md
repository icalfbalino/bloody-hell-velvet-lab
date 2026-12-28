# Bloody Hell Docs — Audit Snapshot Index

Tracked text/ANSI verification snapshots generated from `vp.core`, `vp.theme`, `vp.cli`, `vp.tui`, and `vp.gui` (stored under `docs/snapshots/` — pure UTF-8 text and ANSI cell grids, no binary screenshots).

## CLI Snapshots (`docs/snapshots/cli/`)

Captured against an isolated temporary `--cache-dir` and temporary `.blood` snippet file (deleted after capture):

| File | Command / Scenario | Key Check |
| :--- | :--- | :--- |
| `01_banner.txt` | `vp --no-color` | Banner help matches actual flags, zero ESC bytes |
| `02_theme_nocolor.txt` | `vp theme --no-color` | Specimen renders `[BLOOD]` with zero ESC bytes |
| `03_theme_truecolor.ansi` | `vp theme --truecolor` | 24-bit SGR sequences match `blood-lang.org` tokens |
| `04_list_guide.txt` | `vp list --source guide --no-color` | Offline `blood guide` topics listed |
| `05_list_map.txt` | `vp list --source map --no-color` | Curated `std`/pkg map entries listed |
| `06_search_write_text.txt` | `vp search write_text --reindex --limit 8 --no-color` | Symbol cache rebuilt; `[symbol]` hit ranked #1 (`[828]`) |
| `07_read_overview.txt` | `vp read guide/overview --raw --no-color` | Markdown + runnable Blood block count rendered |
| `08_run_preview.txt` | `vp run <sample.blood> --preview --no-color` | Transparent `vp.sandbox` wrapper preview |
| `09_run_exec.txt` | `vp run <sample.blood> --no-color` | Real `TempDir` execution (`exit=0`) |
| `10_learning_state_flow.txt` | `bookmark`, `progress done`, `note set`, `list --bookmarked --noted`, `note list`, `progress`, `note delete` | Full learning state lifecycle (`[x]*N`, exit 0) |
| `11_diff_unsynced.txt` | `vp diff --no-color` | Shows `(not synced yet)` and `(none)` |
| `12_usage_errors.txt` | Invalid commands, unknown flags, extra args, missing doc | Usage errors exit `2`; missing doc exits `1` |
| `13_tui_help.txt` | `vp-tui --help` | Prints usage and keybindings without alt-screen (`exit=0`) |

## TUI Snapshots (`docs/snapshots/tui/`)

Captured deterministically via `blood test --tag snapshot` (`vp.tui.capture tui snapshots`) using `tui.TestApp` and `std.sys.MemFs`:

| File | Viewport / State | Key Check |
| :--- | :--- | :--- |
| `01_main_120x36.txt` | `120×36` Editorial 2-Pane | Crimson `│ ` rail only on `blood` fences (not `sh`) |
| `01_main_120x36.ansi` | `120×36` ANSI output | Truecolor cell rendering |
| `02_narrow_72x24_collapsed.txt` | `72×24` frame-1 synced | Rail auto-collapsed, compact header & footer (`q quit` visible) |
| `03_narrow_72x24_rail_open.txt` | `72×24` after `b` | Overlay rail toggled open cleanly |
| `04_search_symbol_modal.txt` | `120×36` Search modal (`write_atomic`) | Scrollable modal, `SYM` stamp badge, score `996` |
| `05_runner_output_drawer.txt` | `120×36` Runner Output drawer | `wrapped-run exit=0 9ms`, stdout above preview |
| `06_runner_preview_drawer.txt` | `120×36` Runner Preview drawer (`p`) | Live `WRAPPED PREVIEW` computed from focused snippet |
| `07_notes_multiline_drawer.txt` | `120×36` Notes drawer (2 lines) | `* unsaved  lines: 2 · chars: 24`, `Esc reader` |
| `08_diff_modal.txt` | `120×36` What's New modal (12 diffs) | Scrollable diff list (`A`/`M`/`D`/`R`) + `UPGRADE.md` |
| `09_help_modal.txt` | `120×36` Help modal (`?`) | All wired keys documented clearly (`-Blk`/`+Blk`/`Pvw`/`Drw`) |
| `10_hazard_sanitized.txt` | `120×36` hostile ANSI/OSC 52 input | Zero terminal escape hazards across all 36 rows |

## GUI Verification (`docs/snapshots/gui/`)

| File | Scope | Key Check |
| :--- | :--- | :--- |
| `01_gui_help_and_wsl2.txt` | `vp-gui --help`, WSL2 ELF build, & test results | `57/57` unit/headless/zero-alloc, `6/6` E2E, `ELF 64-bit with debug_info` |
| `02_windows_native_d3d12_pe.txt` | Windows native D3D12 build, `--help`, PE `VersionInfo`, & full tests | `57/57` unit/headless/zero-alloc, `6/6` E2E, `1/1` snapshot, exact PE `VERSIONINFO` (`Bloody Hell Docs`, `0.1.0`) |
| `03_gui_audit_report.txt` | Post-Phase-4 GUI audit & interaction verification | `57/57` unit/headless/zero-alloc + `6/6` E2E on Windows & WSL2; modal scrim isolation, `Shift` shortcuts, responsive modals, separate wide/narrow rail state |
