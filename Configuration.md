# Configuration

The file is `config/patchee.cfg`, under your server folder. Patchee writes it at the first `preInit`, with one key per fix and a plain-English comment above each one. If the file already exists, your values are kept, and a key added by a newer version is appended with its default.

## Changing a value

Stop the server. Open the file. Change a value, never a name. Save, start the server again.

There's no reload command and no config watcher: Patchee reads the file once at `preInit`, builds an immutable snapshot and works from that until the process ends.

The transformers are the one exception: they run before Forge's config exists, so they parse the file themselves at class load. They read the same keys, so the file is still the only place to change anything, and a new value still needs a restart.

## The master switch

`enabled` sits at the top and defaults to `true`. Set it to `false` and Patchee does nothing at all: no pipeline, no feature step, no pollution config write. One banner line still prints, so you can see the jar loaded and chose to stand down.

Every fix also has its own `enable...` key, and all of them default to `true`. Turning one off logs a line at INFO and skips that work. It does not undo an edit made in an earlier boot, such as a config file it rewrote; it stops the work happening again.

## Keys with values

| Key | Default | What it sets |
|---|---|---|
| `extraDollyClasses` | empty | Extra `TileEntity` class names the Dolly should accept, one per line. A name that is not a `TileEntity`, is blacklisted by JABBA or does not exist is ignored. |
| `runSelfTest` | `false` | The one-shot check on the first server tick. |
| `veinConfig.blockLimit` | `64` | The most blocks one vein may have. |
| `veinConfig.radius` | `20` | How far from the first block VeinMiner searches. |
| `veinConfig.blocks` | `minecraft:sand/0,minecraft:sand/1,minecraft:clay,minecraft:gravel` | Blocks that may be vein-mined, as `mod:block` or `mod:block/data`. |
| `veinConfig.extraTools` | empty | Extra items treated as shovels for vein mining. |
| `lightOverlay.maxLightNormal` | `0` | The light level where NEI's F7 overlay draws an X. `0` is pitch dark only, `7` is NEI's own default. Client-side. |
| `glassBreak.minArmourPieces` | `1` | How many of the four armour slots must hold something to count as protected from glass cuts. Clamped to `0..4`. |

## Files Patchee writes outside its own config

A few settings live in another mod's config, because that mod has no API for them.

| File | Written by | Backup |
|---|---|---|
| `config/GregTech/Pollution.cfg` | `PollutionPreload`, from the coremod | Yes, a timestamped `.bak` |
| `config/GregTech/Client.cfg` | `PollutionPreload` when the file exists, and `PollutionVisualsFeature` at `postInit` | Yes, a timestamped `.bak` |
| `config/veinminer/general.cfg` and `config/veinminer/tools-and-blocks.json` | `VeinConfigFeature` | No. Both files are generated in full on every boot |

`PollutionCfgWriter` edits only the keys it owns, so anything else you changed in a GregTech file survives. The VeinMiner pair is not like that: a hand edit there is lost on the next start, and the file says so at the top. Leave `config/veinminer/` alone and change `veinConfig.blocks` instead.

If a pack update replaces one of those files, Patchee writes it again on the next boot. To get the previous GregTech values back, restore the `.bak` next to the file and restart.
