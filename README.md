# DragonFable Damage Calculator

A fan-made damage calculator for DragonFable. Pick equipment, class and stats, set the attack, and see damage, crit chance, resistances and damage per turn.

**Fan-made. Not affiliated with or endorsed by Artix Entertainment.** DragonFable and its item and class data belong to Artix Entertainment.

## Credits
- Based on the original [DF Calculator spreadsheet](https://docs.google.com/spreadsheets/d/1if9TJWmXjs6egsKT501_j5PBmsoclO6tm1f6-XxeO0s/edit?gid=1279638737#gid=1279638737) by Solanaceae, used with their permission.
- Built with the assistance of Claude AI (Anthropic).
- Title font: Black Chancery (public domain, per the notice inside the font file). Menu text uses Noto Serif Bold (SIL Open Font License), loaded from Google Fonts.

## Licence
This project's code, tools and documentation are released under the MIT licence (see `LICENSE`). DragonFable and its names, items, classes and stats belong to Artix Entertainment and are not covered by that licence.

## How it is organised
- `index.html` is the calculator. It loads everything in `data/` when it opens.
- `css/` holds the look: `theme.css` (shared by the calculator and the editor), `calculator.css` and `editor.css`.
- `data/` holds the items (one file per slot, with weapons split by type in `data/weapons/`), `classes.json` and `meta.json`. See `data/FORMAT.md`.
- `tools/editor.html` is the editor for adding or fixing items and classes. See `MAINTAINING.md`.

The calculator only works from the live site. Opening `index.html` by double-clicking it will not load the data, because browsers block local files from doing that.
