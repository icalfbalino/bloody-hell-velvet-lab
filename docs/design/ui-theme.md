# Bloody Hell Docs UI Theme & Design System

Visual design system, exact color palette, typography, syntax highlighting tokens, layout wireframes, and keybinding map derived directly from [https://blood-lang.org/](https://blood-lang.org/).

Implemented as a single pure-`std` source of truth in `pkg/theme` (`vp.theme`).

---

## 1. Aesthetic Direction: *Ink-Stamped Terminal Noir*

- **Dark-only matte canvas (`#0a0a0a`):** No light mode switcher; mirrors the stark proof-sheet look of `blood-lang.org`.
- **Sharp editorial geometry:** `0px` corner radius on boxes, buttons, tabs, drawers, and progress tracks; `2px` radius only on inline crimson ink stamps; `1px` charcoal hairlines; zero drop shadows.
- **Borderless code blocks:** Code sits directly on `#0a0a0a` with monospace programming ligatures (`->`, `=>`, `<=`, `>=`) enabled in code and disabled in prose.
- **Single chromatic focal point:** Blood crimson (`#dc1f3a`) reserved for brand stamps, active tab rules, progress fills, interactive `▸` cues, and syntax keywords.

---

## 2. Exact Color Token Reference (`vp.theme.ColorRole`)

All values match the live CSS tokens extracted from `https://blood-lang.org/`. ANSI-256 indices match `vp.theme.Rgb.to_ansi256` exactly.

| `ColorRole` | Hex | RGB | ANSI-256 | Usage |
| :--- | :--- | :--- | :--- | :--- |
| `Ground` | `#0a0a0a` | `(10, 10, 10)` | `232` | Primary page & reader canvas, code background, stamp text |
| `Surface` | `#131211` | `(19, 18, 17)` | `16` | Interactive buttons, command boxes, drawer/modal surfaces |
| `BadgeSurface` | `#242424` | `(36, 36, 36)` | `234` | Muted pill/badge background (e.g., `v0.0.25`, `release-tag`) |
| `Border` | `#343230` | `(52, 50, 48)` | `59` | Resting `1px` borders on inputs, buttons, modals |
| `HoverBorder` | `#5a5650` | `(90, 86, 80)` | `102` | Hover/focused `1px` border state |
| `Divider` | `#262626` | `(38, 38, 38)` | `234` | Hairline rules between panes, headers, and sections |
| `TabTrack` | `#505050` | `(80, 80, 80)` | `238` | Inactive `1px` baseline beneath uppercase tab bars |
| `TextPrimary` | `#ffffff` | `(255, 255, 255)` | `231` | Active tab labels, hero/lead copy, selected items |
| `TextHeading` | `#f2f2f2` | `(242, 242, 242)` | `254` | Section headings (`h2`, panel headers) |
| `TextBody` | `#e3e1dd` | `(227, 225, 221)` | `188` | Body prose and default code identifiers |
| `TextSecondary` | `#a2a2a2` | `(162, 162, 162)` | `246` | Muted badge text, descriptions, secondary copy |
| `TextMuted` | `#8a8a8a` | `(138, 138, 138)` | `244` | Metadata, paths, line numbers, help hints |
| `TextDim` | `#686868` | `(104, 104, 104)` | `241` | Inactive tabs, dim footer colophon, comments |
| `Crimson` | `#dc1f3a` | `(220, 31, 58)` | `167` | Brand accent, stamp background, active tab bar, progress fill |
| `CrimsonHover` | `#f23652` | `(242, 54, 82)` | `204` | Hover state for crimson stamps & wordmark |
| `CrimsonActive` | `#c0182f` | `(192, 24, 47)` | `161` | Pressed/active state for crimson controls |
| `AlertCrimson` | `#ff4258` | `(255, 66, 88)` | `204` | Pre-alpha notice, drift banner, error/warn callouts |
| `DiffAddText` | `#9ccb7e` | `(156, 203, 126)` | `150` | Diff `+` added lines in What's New overlay |
| `DiffRemoveText` | `#ff4258` | `(255, 66, 88)` | `204` | Diff `-` removed lines in What's New overlay |
| `ProgressTrack` | `#202020` | `(32, 32, 32)` | `234` | Unfilled background track for Learning Progress Bar |

---

## 3. Blood Syntax Highlighting Tokens (`vp.theme.SyntaxToken`)

Mirrors the `.tk-*` syntax highlighter classes from `https://blood-lang.org/`:

| `SyntaxToken` | CSS Class | Hex | RGB | ANSI-256 | Style | Examples |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Keyword` | `.tk-k` | `#dc1f3a` | `(220, 31, 58)` | `167` | Regular | `fn`, `let`, `pub`, `priv`, `needs`, `fails`, `provide`, `match`, `test` |
| `TypeName` | `.tk-t` | `#a8a195` | `(168, 161, 149)` | `145` | Regular | `str`, `u64`, `bool`, `Option`, `Vec`, `SyncChannel`, `IoError` |
| `Function` | `.tk-f` | `#ffffff` | `(255, 255, 255)` | `231` | Regular | `sync_docs`, `load_state`, `write_atomic` |
| `Attribute` | `.tk-a` | `#ffffff` | `(255, 255, 255)` | `231` | Regular | `@derive`, `@tag`, `@target` |
| `StringLit` | `.tk-s` | `#d1bc8c` | `(209, 188, 140)` | `187` | Regular | `"v0.0.25"`, `"guide/effects"` |
| `NumberLit` | `.tk-n` | `#d1bc8c` | `(209, 188, 140)` | `187` | Regular | `0`, `42`, `15_000` |
| `Punctuation` | `.tk-p` | `#686868` | `(104, 104, 104)` | `241` | Regular | `()`, `{}`, `:`, `->`, `=>`, `?` |
| `Comment` | `.tk-c` | `#686868` | `(104, 104, 104)` | `241` | *Italic* | `// comment`, `/// doc` |
| `Identifier` | (default) | `#e3e1dd` | `(227, 225, 221)` | `188` | Regular | Variables, params, module paths |
| `DiffAdd` | `.ic-line[+]` | `#9ccb7e` | `(156, 203, 126)` | `150` | Regular | `+ added line` |
| `DiffRemove` | `.ic-line[-]` | `#ff4258` | `(255, 66, 88)` | `204` | Regular | `- removed line` |

---

## 4. Typography, Spacing & Geometry (`vp.theme.Metrics`)

- **GUI Wordmark:** `"Anton"`, Impact, sans-serif (condensed uppercase `BLOOD` / `BLOODY HELL DOCS`).
- **GUI Headings (`h2`):** `"OpenMono Cond"`, `"IBM Plex Mono"`, monospace; uppercase, weight `500`, `letter-spacing: 0.04em`.
- **Body & Code:** `"OpenMono Kinky"`, `"IBM Plex Mono"`, ui-monospace, Menlo, monospace; `15–16px`, `line-height: 1.65`.
  - **Prose:** ligatures OFF (`calt = 0`).
  - **Code blocks:** ligatures ON (`calt = 1`), tabular numerals.
- **Metrics constants:**
  - `rail_width_px = 260` (`rail_width_cols = 28` in TUI)
  - `radius_px = 0` (`stamp_radius_px = 2` for inline crimson stamps)
  - `active_tab_px = 3` (thick `#dc1f3a` underline in GUI)
  - Spacing scale: `space_1 = 8`, `space_2 = 16`, `space_3 = 32`, `space_4 = 64`

---

## 5. Signature Components

1. **Crimson Rubber-Stamp Badge:** `#0a0a0a` bold text punched out of `#dc1f3a` background (e.g., ` BLOOD `, ` BLOODY HELL DOCS `, ` SYNCED `). In `NoColor` mode renders as `[LABEL]`.
2. **Muted Metadata Pill:** `#a2a2a2` text on `#242424` (e.g., ` v0.0.25 `, ` release-tag `).
3. **Stippled Learning Progress Bar:**
   - GUI: gradient `#b8162e -> #dc1f3a -> #e8324c` with 1px stipple pattern over `#202020` track.
   - CLI / TUI: crimson `▓` blocks over dim `░` blocks plus `done/total` counter.
4. **Borderless Uppercase Tabs:** `ALL   GUIDE   REPO   MAP` separated by gaps over a `1px #505050` rule, with `3px #dc1f3a` underline (GUI) or crimson `▸` prefix (CLI/TUI).
5. **Borderless Code Block + Action Cue:** Transparent `#0a0a0a` background, subtle left crimson rail (`2px #dc1f3a`) for runnable Blood snippets, interactive cue `▸ run (r)` / `▸ check (r)`.

---

## 6. Editorial 2-Pane Wireframes (TUI & GUI)

### A. Main View (`>= 88 cols` / Desktop `1200px+`)

```text
+----------------------------------------------------------------------------------+
| [BLOOD] BLOODY HELL DOCS  [v0.0.25]  release-tag        SYNC (S)  DIFF (W)  ?    |
+----------------------------+-----------------------------------------------------+
| ALL  ▸ GUIDE  REPO  MAP    | ! DRIFT: installed v0.0.26 != synced v0.0.25 [S]    |
| -------------------------- +-----------------------------------------------------+
| [Filter docs...]           | [GUIDE]  effects                    * Bookmark (m)  |
|                            | EFFECTS, ERRORS AND DIAGNOSTICS     [x] Done (d)    |
| > Getting Started          | --------------------------------------------------- |
|   [x] overview             |                                                     |
|   [x] language             | Functions declare ambient services in `needs` and   |
|   [ ] ownership            | recoverable errors in `fails` after `-> Return`:    |
| ▸ [ ] effects              |                                                     |
|   [ ] bytes                | | fn load(p: str) -> str needs { Fs } fails { E }   |
|   [ ] packages             | |     std.sys.Fs.read_text(p)?                      |
|                            | |                                  ▸ run snippet (r)|
| > Repo Docs                |                                                     |
|   [ ] targets.md           | --------------------------------------------------- |
|   [ ] style.md             | NOTES (1) · press `n` to edit · `r` to run block #1 |
|                            |                                                     |
| -------------------------- |                                                     |
| PROGRESS                   |                                                     |
| ▓▓▓▓▓▓▓▓▓░░░░░░░ 7/12      |                                                     |
+----------------------------+-----------------------------------------------------+
| j/k scroll · / search · b rail · m mark · d done · n notes · r run · S sync · q  |
+----------------------------------------------------------------------------------+
```

### B. On-Demand Bottom Drawer (`RUNNER OUTPUT` / `NOTES`)

```text
+----------------------------------------------------------------------------------+
| ▸ RUNNER OUTPUT   NOTES                              [RunMode.Test]  exit 0  42ms|
| -------------------------------------------------------------------------------- |
| ok listed=0 picked=1 executed=1 passed=1 failed=0 skipped=0 refused=0            |
|                                                                      [Esc close] |
+----------------------------------------------------------------------------------+
```

### C. Modal Overlay — Fuzzy Search (`Ctrl+K` or `/`)

```text
        +--------------------------------------------------------------+
        | SEARCH  > eff_                                  [Ctrl+K/Esc] |
        | ------------------------------------------------------------ |
        | ▸ guide/effects          Effects, Errors & Diagnostics  [98] |
        |   repo/docs/guide/...    Layer forwarding rules         [71] |
        |   map/std.sys.Fs         needs { std.sys.Fs }           [64] |
        | ------------------------------------------------------------ |
        | ALL · GUIDE · REPO · MAP                   Enter open · Tab  |
        +--------------------------------------------------------------+
```

### D. Modal Overlay — What's New Sync Diff (`W` or after `S`)

```text
        +--------------------------------------------------------------+
        | [SYNCED] WHAT'S NEW  v0.0.24 -> v0.0.25                [Esc] |
        | ------------------------------------------------------------ |
        | M  docs/guide/effects.md                  +18  -4            |
        | A  docs/features/verify-model.md          +92  -0            |
        | D  docs/legacy/old-syntax.md               +0 -41            |
        | ------------------------------------------------------------ |
        | + UPGRADE.md: `let mut` removed; use plain `let`             |
        | - Removed deprecated `recur(..)` example                     |
        +--------------------------------------------------------------+
```

### E. Narrow Terminal Collapse (`< 88 cols`)

When viewport width `< 88` columns, the Left Rail auto-collapses to keep the Reader Canvas readable; pressing `b` toggles the rail back as a temporary overlay drawer.

---

## 7. Unified Keybinding Map (TUI & GUI)

| Key | Action | Scope |
| :--- | :--- | :--- |
| `j` / `k` (or `Down` / `Up`) | Move selection / scroll document | Global |
| `Enter` | Open selected doc / jump to search hit | Rail / Search |
| `Ctrl+K` or `/` | Open Fuzzy Search modal | Global |
| `b` | Toggle Left Rail visibility | Main view |
| `m` | Toggle bookmark on active doc | Reader / Rail |
| `d` | Toggle completed checkmark on active doc | Reader / Rail |
| `n` | Toggle Bottom Drawer on `NOTES` tab | Main view |
| `r` | Run focused `.blood` snippet in `TempDir` | Reader |
| `S` | Run explicit Hybrid Sync | Global |
| `W` | Open What's New diff modal | Global |
| `Tab` | Cycle focus (Rail -> Reader -> Drawer -> Tab strip) | Global |
| `Esc` | Close active modal or bottom drawer | Overlay / Drawer |
| `?` | Show keybinding reference modal | Global |
| `q` | Quit application cleanly | Global |

---

## 8. CLI Color Mode Resolution (`vp.theme.detect_mode`)

Priority order (first match wins):

1. Explicit `--no-color` flag -> `ColorMode.NoColor`
2. Explicit `--ansi256` / `--truecolor` override (CLI flags)
3. `NO_COLOR` env var set and non-empty -> `ColorMode.NoColor`
4. `TERM == "dumb"` -> `ColorMode.NoColor`
5. `COLORTERM == "truecolor"` or `"24bit"` -> `ColorMode.TrueColor`
6. `WT_SESSION` set and non-empty (Windows Terminal) -> `ColorMode.TrueColor`
7. `TERM_PROGRAM` in `{"vscode", "iTerm.app", "WezTerm", "ghostty"}` -> `ColorMode.TrueColor`
8. Default fallback -> `ColorMode.Ansi256`

In `ColorMode.NoColor`, **zero `0x1b` ESC bytes** may be emitted anywhere in stdout.
