# Configuration

For a server owner who has the jar installed and wants to change what it does.

Deeper: [docs/guide/CONFIGURING.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/guide/CONFIGURING.md).

## Where the file lives

`config/patchee.cfg`, under your server folder.

Patchee writes it at the first `preInit`. If the file already exists, Patchee keeps the values it finds. A key added by a newer version is appended with its default.

The file has one category and flat keys:

```
general {
    B:enabled=true
    B:enableDollyFix=true
    I:veinConfig.blockLimit=64
}
```

Each key carries a comment taken from the feature's own description, so the file explains itself. Do not hand-edit the comments; they are rewritten from the registry on the next boot.

## The master switch

`enabled` is the master switch. It defaults to `true`.

Set it to `false` and Patchee does nothing at all: no pipeline, no feature step, no pollution config write.

One banner line still prints, so you can see the jar loaded and chose to stand down.

Every feature also has its own `enable...` key. Every per-feature switch defaults to `true`.

A feature with its switch off logs its disabled message at INFO and returns SKIPPED. Turning it off does not undo an edit it made in an earlier boot; it stops it doing the work again.

## Restart rule

Change the file, then restart the server.

Patchee reads the config once at `preInit` and publishes a snapshot. There is no reload command and no config watcher. `/reload` does not re-read it.

The transformers are the one exception, and only in where they read from. They run before Forge's config exists, so they parse `config/patchee.cfg` themselves at class-load time. They read the same keys, so the file stays the single source of truth. A new value still needs a restart.

## Advanced keys

| Key | Default | What it does |
|---|---|---|
| `extraDollyClasses` | empty | Extra `TileEntity` class names the JABBA Dolly should accept |
| `runSelfTest` | `false` | One-shot check of every patched decision on the first tick |
| `veinConfig.blockLimit` | `64` | The most blocks one vein may have |
| `veinConfig.radius` | `20` | How far from the first block VeinMiner searches |
| `veinConfig.blocks` | `minecraft:sand/0,minecraft:sand/1,minecraft:clay,minecraft:gravel` | Blocks that may be vein-mined |
| `veinConfig.extraTools` | empty | Extra items accepted as shovels for vein mining |
| `lightOverlay.maxLightNormal` | `0` | Light level where NEI's F7 overlay draws an X. Client-side only |
| `glassBreak.minArmourPieces` | `1` | Filled armour slots that count as protected. Clamped to `0..4` |

`lightOverlay.maxLightNormal` reads 0 as pitch dark only; 7 is NEI's own default.

`extraDollyClasses` ignores a name that is not a `TileEntity`, a class JABBA blacklists, or a class that does not exist.

## Files Patchee writes outside its own config

Two features and the coremod rewrite another mod's config, because that mod has no API for the setting.

| File | Written by | Keeps a `.bak` |
|---|---|---|
| `config/GregTech/Pollution.cfg` | `PollutionPreload` (coremod) | Yes |
| `config/GregTech/Client.cfg` | `PollutionPreload` if the file exists, **and** `PollutionVisualsFeature` at postInit | Yes |
| `config/veinminer/general.cfg` | `VeinConfigFeature` | No |
| `config/veinminer/tools-and-blocks.json` | `VeinConfigFeature` | No |

`Client.cfg` has two writers: `PollutionPreload` writes it when the file already exists, and `PollutionVisualsFeature` writes it again at postInit.

`PollutionCfgWriter` edits only the keys it owns, so a hand edit elsewhere in a GregTech file survives.

The VeinMiner pair is different. `VeinConfigFeature` generates both files in full on every boot, so a hand edit there is lost. The file says so at the top.

`PollutionConfigFeature` is not a writer. At postInit it sets the same values in memory and reads the file to log what it actually says.

If a pack update replaces one of these files, Patchee writes it again on the next boot. To get the previous GregTech values back, restore the `.bak` next to the file and restart.

## Rules

- Add a key; never rename one.
- Names, defaults and comments are user-facing.
- [docs/SETTINGS.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/SETTINGS.md) is authoritative for every key.
- Do not lower pollution numbers or touch `GTPacketPollution`; that is outside the contract.

## See also
[[Installing-On-Your-Server]] · [[Troubleshooting]] · [[Config-And-Toggles]]
