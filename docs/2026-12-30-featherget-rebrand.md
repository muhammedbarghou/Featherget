# Featherget: visual rebrand, design

Status: **approved by Muhammed, 2026-12-30**. Covers the icon, colour, theme and display name for the window, the browser extension and the website. Layout, behaviour and the terminal view do not change.

Marks: **[M]** Muhammed decided this. **[C]** Claude's call; change it freely.

## Why

The white download arrow on a blue square is clear, but it looks like many other download apps. The product gets a new name and a look of its own, while the binaries, config and state stay where they are.

**Goals**

- One name, icon and palette across window, extension and website.
- A calm teal replaces the blue; light and dark themes stay, with softer neutrals and a little more space.
- Zero breakage for existing installations: no command, path, service, package or crate is renamed. **[M]**

**Not in this phase:** renaming the binary, crates, config or state folders, `.deb` package, systemd service, browser host name or extension ID; layout changes; terminal-view status colours.

**It has failed if** an existing install needs to re-add downloads, the CLI commands change, the window or extension becomes harder to read, or the icon is unclear at 32 px.

## Naming

Two different things, kept separate everywhere:

| Use **Featherget** | Keep **dlm** |
|---|---|
| Window title and sidebar brand | Commands: `dlm get`, `dlm start`, `dlm daemon`, … |
| Extension name, panel heading, README prose | Paths and files: `/usr/bin/dlm`, `~/.config/dlm/`, `~/.local/share/dlm/`, `dlm.service`, `dlm.lock`, `dlm_<version>_amd64.deb` |
| `--help` description | Crates (`dlm-core`, `dlm-cli`, `dlm-gui`), `dlm <version>` output |
| App launcher label (`Name=Featherget` in `dlm.desktop`) | Tauri identifier and desktop filename (`dlm.desktop`), browser host name `io.github.muhammedbarghou.dlm`, extension ID, icon filenames |

**Rule of thumb:** "Featherget" for the product in prose; `dlm` for anything literal the user types, runs or opens.

## Icon

One mark: a white feather pointing down on a teal rounded-square tile. The tile keeps the mark readable in taskbars, the extension toolbar and on light or dark backgrounds. **[M]**

- Master: `crates/dlm-gui/icons/icon.svg`, 1024 × 1024, rounded square (corner radius 224), teal fill, white feather.
- Feather: one filled silhouette with a clear shaft, a downward tip and 3–4 barb notches; no thin strokes, gradients, text or fine details.
- Clear space: about 12% of the tile on every side.
- Exports (same filenames as before): `icons/32x32.png`, `icons/128x128.png`, `icons/128x128@2x.png` (256 px), `icons/icon.png` (512 px), and `extension/icon.png` (128 px).
- Sidebar logo: an inline 24 × 24 feather symbol in `index.html`, white on the teal `.logo` tile. The `Downloading` filter and status icons keep the download arrow.
- Test on light and dark backgrounds at 32 px before accepting.

## Colour

Calm teal primary; completion green moved towards a leafy hue so it stays distinct from teal; softer cool-neutral surfaces. Values are OKLCH, as the existing stylesheet uses. **[M]**

### Window — light

| Token | OKLCH | Approx. hex |
|---|---|---|
| `--background` | `oklch(0.985 0.004 190)` | `#f7fbfb` |
| `--foreground` | `oklch(0.28 0.02 200)` | `#1d2c2d` |
| `--card` | `oklch(1 0 0)` | `#ffffff` |
| `--primary` | `oklch(0.52 0.095 190)` | `#007a75` |
| `--primary-foreground` | `oklch(1 0 0)` | `#ffffff` |
| `--secondary` | `oklch(0.62 0.13 150)` | `#429c5a` |
| `--accent` | `oklch(0.72 0.09 195)` | `#57b6b6` |
| `--muted` | `oklch(0.94 0.006 190)` | `#e7ecec` |
| `--muted-foreground` | `oklch(0.47 0.02 200)` | `#4e5e5f` |
| `--border` | `oklch(0.90 0.006 190)` | `#dadfdf` |
| `--destructive` | unchanged `oklch(0.577 0.245 27.325)` | |
| `--warning` | unchanged `oklch(0.769 0.165 70)` | |

### Window — dark

| Token | OKLCH | Approx. hex |
|---|---|---|
| `--background` | `oklch(0.21 0.012 200)` | `#121a1a` |
| `--foreground` | `oklch(0.96 0.006 185)` | `#eef3f2` |
| `--card` | `oklch(0.25 0.012 200)` | `#1b2324` |
| `--primary` | `oklch(0.74 0.105 185)` | `#4dc0b3` |
| `--primary-foreground` | `oklch(0.20 0.02 200)` | `#0a191a` |
| `--secondary` | `oklch(0.72 0.13 150)` | `#62bb78` |
| `--accent` | `oklch(0.78 0.09 190)` | `#6ccac4` |
| `--muted` | `oklch(0.29 0.012 200)` | `#252d2e` |
| `--muted-foreground` | `oklch(0.72 0.015 195)` | `#9aa8a7` |
| `--border` | `oklch(0.32 0.012 200)` | `#2c3535` |
| `--destructive` | unchanged `oklch(0.5494 0.1993 25.1156)` | |

Neutral tokens (`--sidebar*`, `--input`, `--ring`, shadows) move to the same cool-neutral family, and the dialog backdrop loses its blue tint.

### Extension

`extension/popup.css` maps the same roles to hex, light and dark:

| Variable | Role | Light | Dark |
|---|---|---|---|
| `--back` | card | `#ffffff` | `#1b2324` |
| `--text` | foreground | `#1d2c2d` | `#eef3f2` |
| `--quiet` | muted-foreground | `#4e5e5f` | `#9aa8a7` |
| `--line` | border | `#dadfdf` | `#2c3535` |
| `--hover` | muted | `#e7ecec` | `#252d2e` |
| `--accent` | primary | `#007a75` | `#4dc0b3` |
| `--bad` | destructive | `#b42318` | `#ff9b8f` |

### Website (outside this repo)

Use the table values above: teal primary `#007a75` light and `#4dc0b3` dark, cool-neutral surfaces, the same feather tile as the favicon and logo.

## Space

Layout is unchanged. Only padding and gaps grow a little: **[C]**

- `main` padding `18px 20px` → `22px 24px`
- header padding → `16px 14px 16px 24px`
- sidebar padding `16px 12px` → `20px 14px`
- cards gap `14` → `16`, bottom margin `16` → `20`, card padding `14px 16px` → `16px 18px`
- rows `min-height 62` → `68`, padding `11px 16px` → `13px 18px`
- dialog padding `20` → `24`, form gap `14` → `18`

## Terminal view

Status colours in `dlm tui` stay as they are: green done, yellow paused, red failed. **[M]**

## What changes, by file

1. Icons: `crates/dlm-gui/icons/*` (plus master `icon.svg`), `crates/dlm-cli/extension/icon.png`.
2. Window theme and space: `crates/dlm-gui/ui/style.css`.
3. Window branding: `crates/dlm-gui/ui/index.html` (title, brand text, feather symbol, product prose), `problem.js` and `settings.js` only where the text means the product, not the `dlm` binary/path/service.
4. Window title and launcher label: `crates/dlm-gui/tauri.conf.json` (`title`, `longDescription`), `crates/dlm-gui/dlm.desktop` (`Name=Featherget`). `productName` stays `dlm`.
5. Extension: `extension/manifest.json`, `popup.html`, `popup.css`, `background.js` (user-visible refusal text), `extension/icon.png`.
6. CLI presentation: `dlm-cli/src/main.rs` (`about`), `browser/install.rs` user-facing messages; paths, host name, extension ID and tests about `dlm` stay.
7. Docs: `README.md` branding (commands stay `dlm`), refreshed `docs/window.png`, `CLAUDE.md` current-milestone line.
