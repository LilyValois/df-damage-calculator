# Data format

Items are in one file per slot (`weapons.json`, `helms.json`, `capes.json`, `necklaces.json`, `belts.json`, `rings.json`, `trinkets.json`, `bracers.json`). Each file is a list with one item per line:

    {"name":"Exalted Apotheosis","level":90,"da":0,"dc":1,"type":"Scythe","element":"Good / Evil","damage":[94,106],"stats":{"Block":6,"Crit":15,"STR":24,"All":10,"Health":-20}}

- `name`, `level`: as shown in the game.
- `da`, `dc`: 0 = not DA / not DC, 1 = DA / DC, 2 = optionally DA / DC (the item exists either way).
- `cos`: optional, `true` for cosmetic items (the game's Cos tag). Cosmetic items have no stats or damage, are shown as "Cosmetic" on their card, and never win a name lookup over a real item with the same name.
- `type`, `element`: optional text. `damage`: weapons only, [low, high].
- `stats`: stat name to number. Allowed names: STR, DEX, INT, CHA, LUK, END, WIS, Crit, Bonus, Melee Def, Pierce Def, Magic Def, Block, Parry, Dodge, All, Immobility, Health, Mana, Shrink, and the elements (Bacon, Darkness, Disease, Energy, Evil, Fear, Fire, Good, Ice, Light, Metal, Nature, None, Poison, Silver, Stone, Water, Wind).
- An item is identified by name + level + da + dc, so those four together must be unique.

`classes.json` maps a class name to its values:

    "Cryptic": {"cm":2,"crit":5,"xc":50,"mpm":5,"bpd":[0,0,0],"res":{},"pas":"C"}

- `cm`: crit modifier as a multiplier (1.75 = 175%). `crit`: base Crit. `xc`: extra Crit chance on top.
- `mpm`: Melee/Pierce/Magic avoidance. `bpd`: Block, Parry, Dodge. `res`: resists by name.
- `pas`: "" none, "C" Paranoia (Crit stacks), "R" Focus (crit modifier stacks).
- The Custom class is built into the page and is not listed here.

`meta.json`: `{"updated":"2026-12-11","format":1}`. The date (year-month-day) is shown under the page title as, for example, "11 Dec 2026". An optional `"note"` text can be added and is shown after the date. The editor's "Download meta.json" button writes today's date.
