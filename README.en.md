# Digimon Story: Time Stranger — Full Codex & Evolution Graph

[简体中文](README.md) | **English** | [日本語](README.ja.md)

An **offline field guide plus interactive evolution graph**: base stats, Lv.1 / Lv.99 values, resistances, skills and profiles for all 476 Digimon, plus 1,117 evolution relations. The whole site is a single `index.html` — no build step, no dependencies, works offline.

| Entry | Link |
|---|---|
| Online | https://kazuko2012.github.io/digimon-time-stranger-codex/ |
| Offline single file (~2.9 MB, icons inlined) | `dist/digimon-time-stranger-codex-single.html` |
| Source / changelog / issues | https://github.com/Kazuko2012/digimon-time-stranger-codex |

> Data and viewer code only — no game files, saves or cracks. A personal project: free, no ads, no tracking.

## Screenshots

<table>
<tr>
<td width="50%"><img src="docs/preview/cards-light.jpg" alt="Codex cards"></td>
<td width="50%"><img src="docs/preview/lineage-form.jpg" alt="Evolution graph"></td>
</tr>
<tr>
<td><sub>Codex grid: 476 Digimon ordered by stage, each card showing stage, attribute and evolve-from / evolve-to counts</sub></td>
<td><sub>Lineage graph: expands every ancestor and descendant of the selected Digimon; parallel chains light up together on hover</sub></td>
</tr>
<tr>
<td><img src="docs/preview/drawer-fixed-header.jpg" alt="Detail drawer"></td>
<td><img src="docs/preview/route-finder.jpg" alt="Route finder"></td>
</tr>
<tr>
<td><sub>Detail drawer: the header is a fixed block — no translucent band, no content bleeding through while scrolling</sub></td>
<td><sub>Route finder: No.153 → No.316 in 5 steps (1 de-evolution), each step with direction, stage and conditions</sub></td>
</tr>
</table>

<img src="docs/preview/cards-dark.jpg" alt="Dark theme" width="100%">

Dark theme: both themes follow the system, switching cards, graph and drawer together.

## Quick start

Open the link → type a name or number in the search box (`Agumon`, `アグモン`, `21`) → open a card, or switch to **Lineage** to see where it sits in the network. Works on phones too.

## What it does

- **Evolution**: conditions, pre-evolutions and evolutions per Digimon; shortest chain between any two, plus equal-length alternatives (de-evolution optional)
- **Stats**: Lv.1 / Lv.99, growth per level, Lv.99 across 16 personalities, species and elemental resistances, full skill table
- **Lineage**: expand ancestors and descendants around any center, hover to highlight the whole chain (parallel routes light up together), zoom, pan, waterfall outline, minimap
- **Filtering**: by stage / attribute / condition (no condition, level, DLC), with a live "showing N / 476"
- **Languages**: UI in Chinese / EN / Japanese; the detail card has its own language switch for checking Japanese names
- **Sharing**: copy any state (view, center, search, filters, route, theme) as a link; deep links like `?view=lineage&d=092`
- **Images**: per-file or sprite-sheet loading, five card sizes, no-image mode, day/night themes

## Keyboard

`/` or `⌘K` search · `←→` previous/next (or change lineage center) · `Alt+←/→` lineage history · `L` lineage / `C` cards · `F` fit · `Enter` open · `?` shortcuts · `Esc` close

## Data & layout

```
index.html                 the site (data inlined; edit this)
assets/icons/001..476.webp 112×112 icons
assets/sprites/            25-column sprite sheets
scripts/build_single.py    bundles the offline single file
dist/                      build output
```

476 Digimon, 1,117 relations (form switches included, not counted as generations), 20 form entries.

## Run / build / deploy

```bash
python3 -m http.server 8000      # or just open index.html
python3 scripts/build_single.py  # → dist/digimon-time-stranger-codex-single.html
```

Push to `main` and GitHub Actions publishes to Pages (set Source to **GitHub Actions**). If deploy fails with `Fetching artifact metadata failed`, rerun the whole workflow — not "rerun failed jobs".

## FAQ

- **Numbers differ from my game?** Data is compiled from Japanese guide sites (DLC included); your patch version may differ — trust the game.
- **Why does an entry say "not collected yet"?** Forms added by free updates have no verifiable stat source yet; better empty than wrong.
- **Offline?** Yes — the single file embeds all 476 icons.

## Changelog

### 2026-12-07

- Fixed the drawer header collapsing on itself when the panel is dragged narrow: the language group covered the tab bar and the prev/next buttons were pushed out of view
- Header and tab bar now share a single sticky block, so scrolling or resizing keeps one layer instead of two competing ones; the compact layout now kicks in below 750px instead of 720px
- In the lineage view the dashed form-switch link used to run down the column centre and got hidden behind sibling cards; it now takes a bracket-shaped detour on the left of the column, so it stays visible and the "form" label moves with it
- Drawer header got denser: in a narrow drawer the language switch moves up beside the tool buttons and the pager keeps a single row; on phones the language pills sit inline with Prev/Next, saving a whole row
- On mobile the route finder's start/end cards and each step card were enlarged: icons 36→46px, names 13→15px, condition lines bumped up; the compact long-route layout scales up a notch too
- The drawer header is now a real fixed header outside the scroll container: no more transparent band at the top, content bleeding through, or Safari misalignment; it is just one nav row plus one tab row, with fold/full/copy/close sitting on the same line
- Fixed the language switch colliding with the close button around 600px wide; the header now always reserves room for the tool buttons, and the page sends a no-cache header so browsers do not keep serving an old build
- Fixed 641–900px layouts (tablet / half-screen windows, common on Retina Macs) where the Back button overlapped Prev, the language switch was pushed to a second row and the content started 56px too low; that range now uses the same single nav row + single tab row
- Version unchanged (still v1.11.14)


### 2026-12-06

- Added **No.476 Terriermon Assistant** (テリアモン助手), the playable from the free update of 9 July 2026, obtained as a Mode Change of Terriermon — now 476 Digimon / 1,117 relations
- Hung under Terriermon on a dashed "form" link (same stage, not a generation); names in three languages; icon reuses Terriermon's until a field-guide screenshot exists
- Form entries now read "— (obtained by form switch)" instead of looking like initial forms; stats-less forms explain themselves instead of a blank tab
- All icons render with rounded corners (cards, lineage, list, drawer, routes, sprites) — CSS clipping only, image files untouched
- Same day: parallel chains highlighted together, visual baseline and accessibility pass, light-theme search text, footer alignment, drag-ghost fix

Older history lives in [Releases](https://github.com/Kazuko2012/digimon-time-stranger-codex/releases) and the commit log.

## Sources

Data from AppMedia's Time Stranger codex; English/Japanese names and profiles cross-checked against the official digimon.net encyclopedia. Offline fan compilation for reference only; all rights belong to their owners.

## License

Personal use and sharing with attribution; no commercial use.
