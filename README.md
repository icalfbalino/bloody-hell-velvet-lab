# Velvet Pulse (`lab-velvet-pulse`)

Personal cross-platform (Windows native + WSL2) CLI, TUI, and GUI documentation browser and learning companion for the [Blood](https://blood-lang.org/) programming language.

Combines upstream docs from `anomalyco/blood` (synced via Git sparse-checkout) with local Blood toolchain docs (`blood guide`, `blood map`), styled after [https://blood-lang.org/](https://blood-lang.org/) (*Ink-Stamped Terminal Noir*).

## Workspace Layout

| Path | Package | Purpose |
| :--- | :--- | :--- |
| `pkg/core` | `vp.core` | Shared domain types, typed-effect services (`Git`, `BloodCli`, `Sandbox`), sync engine, `pkg/fuzzy` search, `pkg/md` rendering, atomic JSON state, and sandbox runner |
| `pkg/theme` | `vp.theme` | Pure-`std` `blood-lang.org` palette, `.tk-*` syntax tokens, layout metrics, and ANSI/256/NoColor helpers (`caps: []`) |
| `apps/cli` | `vp.cli` | Full Phase 1 CLI (`sync`, `list`, `read`, `search`, `diff`, `run`, `bookmark`, `progress`, `note`, `theme`) |
| `apps/tui` | `vp.tui` | Interactive Editorial 2-Pane terminal UI reader (`pkg/tui` over zero-C `pkg/terminal`) |
| `apps/gui` | `vp.gui` | Native Windows GUI reader (planned Phase 4, via `pkg/ui` + `ui.app`) |

The workspace is pinned to `toolchain: "0.0.25"` in `workspace.blood`.

## Design Blueprint

| Document | Scope |
| :--- | :--- |
| [docs/design/architecture.md](./docs/design/architecture.md) | 5-package DAG, typed-effect services, capability matrix, domain schemas, Windows/WSL2 guardrails |
| [docs/design/workflows.md](./docs/design/workflows.md) | Offline-first startup, hybrid sync & diff, indexing & fuzzy search, learning state, smart sandbox runner |
| [docs/design/ui-theme.md](./docs/design/ui-theme.md) | Exact `blood-lang.org` tokens, `.tk-*` syntax colors, typography, Editorial 2-Pane wireframes, keybindings |
| [docs/design/testing.md](./docs/design/testing.md) | 4-layer Blood testing pyramid (`MemFs`/fakes, `pkg/verify`, headless UI, tagged E2E) |

## Local Cache Locations (Outside Git)

Upstream mirror files and personal learning state are kept outside this repository:
- **Windows:** `%LOCALAPPDATA%\velvet-pulse\` (`mirror\`, `state.json`)
- **WSL2 / Linux:** `~/.cache/velvet-pulse/` (`mirror/`, `state.json`)

## Prerequisites

- **Windows native:** Blood `0.0.25`, LLVM/Clang 16+ with `lld-link`, MSVC C++ Build Tools, Windows SDK
- **WSL2 Ubuntu 22.04:** Blood `0.0.25`, Clang 16+ (`clang-18` + `lld-18`)

## Quick Commands

```sh
blood check
blood lint
blood test --skip-tag e2e
blood test --tag e2e

# Interactive TUI (Editorial 2-Pane Reader)
blood run vp.tui.main

# CLI Commands
blood run vp.cli.main
blood run vp.cli.main -- sync
blood run vp.cli.main -- list --source guide
blood run vp.cli.main -- search effects
blood run vp.cli.main -- read guide/overview
blood run vp.cli.main -- run guide/effects --block 0
blood run vp.cli.main -- bookmark guide/effects
blood run vp.cli.main -- progress done guide/effects
blood run vp.cli.main -- note guide/effects set "Key takeaway"
blood run vp.cli.main -- diff
blood run vp.cli.main -- theme
```

### TUI Keybindings

`j`/`k` (or arrows) move/scroll · `Enter` open · `/` or `Ctrl+K` fuzzy search · `1..5` source tabs · `b` toggle rail · `m` bookmark · `d` mark done · `n` notes drawer (`Ctrl+S` save) · `r` run snippet · `]` next snippet · `S` sync · `W` What's New diff · `Tab` cycle focus · `?` help · `Esc` close overlay · `q` quit.

Global CLI flags: `--no-color`, `--ansi256`, `--truecolor`, `--cache-dir <path>`.

See [ROADMAP.md](./ROADMAP.md) for the locked design decisions and phased implementation plan.
