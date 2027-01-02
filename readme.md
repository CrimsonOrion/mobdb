# MobDB
MobDB is an Ashita v4 addon that shows information about the monster you have targeted: its level, job, how it detects you, weaknesses, immunities, drops and more. It is in the same vein as ibar. Most users only need to load the addon.

MobDB was created by [Thorny](https://github.com/ThornyFFXI/mobdb). This version is maintained by [CrimsonOrion](https://github.com/CrimsonOrion/mobdb).

## Installing ##
Put this folder at `Ashita/addons/mobdb`, then type `/addon load mobdb` in game.

## Commands ##
`/md` works in place of `/mobdb`.

| Command | What it does |
|---|---|
| `/mobdb` or `/mobdb config` | Opens the settings window |
| `/mobdb detail` | Switches between the bar and the detailed view |
| `/mobdb reset` | Returns the window to the top left of the screen, if it was dragged offscreen or lost after a resolution change |
| `/mobdb query item [name or id]` | Lists the mobs that drop an item or can have it stolen |

## Changing What Is Shown ##
Type `/mobdb config` and click **Edit Tokens** to change the text for each type of target. **Help** in that window lists every token. Settings can be saved for one character or for all characters.

Some useful tokens:
- `$drops` and `$steals` list items on one line. `$dropssplit` and `$stealssplit` put each item on its own line.
- `$immunity` shows the status effects the mob is immune to.
- `$notes` shows elemental resistance ranks and other notes.
- `$LB` starts a new line.

For example, `$name$joblevel $aggro$LB$physmagic$LBSteal: $steals`

MobDB hides itself during cutscenes and while the game interface is hidden.

## Finding Who Drops An Item ##
`/mobdb query item` groups its results by zone, with your current zone first, e.g. `/mobdb query item "Iron Ore"`. Quotes are optional. A partial name lists the matching items if more than one matches.
- Add `here` (or `current zone`) to only show your current zone: `/mobdb query item Iron Ore here`
- Add `in` and a zone name, full or partial, to only show that zone: `/mobdb query item Iron Ore in Gustav Tunnel`. A partial name such as `in altepa` includes every matching zone. Quote the item name if it contains the word "in".

## Accuracy ##
The mob data comes from [LandSandBoat](https://github.com/LandSandBoat/server), a server emulator, so some of it may differ from retail. Known differences are corrected in `tools/lsb_corrections.json`. Dynamis - Divergence and Odyssey have little or no data.

Found a mob with wrong or missing info? [Report it here](https://github.com/CrimsonOrion/mobdb/issues/new?template=wrong-mob.yml).

## Regenerating Data From Current LandSandBoat ##
LandSandBoat now keeps mob data in YAML (data/ecosystems.yaml and data/zones/*/mobs.yaml) instead of the SQL tables the in-game importer reads. `tools/update_lsb_data.py` builds `data/` from that YAML. It needs Python 3.10+ and PyYAML:
```
python -m pip install -r tools/requirements.txt
python tools/update_lsb_data.py
```
- The LSB commit is pinned in `tools/lsb_source.json`. Add `--refresh` to move the pin to the head of LSB's `base` branch, or `--source <path>` to use a local checkout.
- Mob names come from your client's entity DATs (install folder read from the registry, or pass `--ffxi <path>`), so names match the game exactly.
- Elemental resistance ranks, which affect how often spells land rather than their damage, are written to each mob's Notes. Add `$notes` to your layout to see them.
- Retail corrections from `tools/lsb_corrections.json` are applied every time the data is generated.
- Use LSB data from around the same time as your client. Game updates can shift mob ids, and mismatched spawns are skipped.
- `tools/lsb_id_shifts.json` lists zones where LSB's mob ids are behind the client's, so they can be lined up. Each entry is only used while it helps.
- Zones LSB has no spawns for keep their existing files unless you pass `--prune`. `tools/last_generation_report.txt` lists spawns skipped because LSB placed them on a different entity than the client shows.

## Generating Data For Your Custom Server ##
This is for advanced users. If your server is based on current LSB, use the script above with `--source <path>` pointing to your server source.

For servers that still keep mob data in SQL, use the in-game importers:
1. Change line 2 of `import_lsb.lua` or `import_wings.lua` to your FFXI install path.
2. Load the addon to create its configuration folder, or reload it if you changed the path.
3. Copy these files from your server source to `Ashita/config/addons/mobdb/input/`:
    - mob_droplist.sql
    - mob_family_system.sql
    - mob_groups.sql
    - mob_pools.sql
    - mob_resistances.sql (only for LSB-based servers, wings based won't have this)
    - mob_spawn_points.sql
    - mob_spell_lists.sql
4. Type `/mobdb import lsb` or `/mobdb import wings` in game. This may take several minutes.
5. Copy the files from `Ashita/config/addons/mobdb/output/` to `Ashita/addons/mobdb/data`.

## License ##
The addon code is MIT licensed; see `LICENSE`. The files in `data/` are generated from [LandSandBoat](https://github.com/LandSandBoat/server) and are licensed under GPL-3.0-or-later; see `data/COPYING`.

> **AI disclosure:** The changes in this fork were written with AI assistance (Anthropic's Claude) at my direction. The original addon is the work of its authors, credited above.
