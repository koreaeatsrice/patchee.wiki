# Configuration

For a server owner changing what Patchee does. Every key with its default is in
[SETTINGS.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/SETTINGS.md).

## The file

`config/patchee.cfg` is a normal Forge config file. Patchee creates it at the first start with every key and a
plain-language comment per key. One category, `general`, flat keys:

```ini
general {
    B:enabled=true
    B:enableDollyFix=true
    B:enableMattockFix=true
    I:veinConfig.blockLimit=64
}
```

A key added by a newer Patchee version is appended with its default. Existing values are kept.

## The master switch

`enabled=false` means Patchee does nothing: no pipeline, no feature step, no pollution config write. Every feature
also has its own `enable...` key. A feature with its switch off logs a line and skips.

Turning a feature off does not undo an edit it made in an earlier boot, such as a config file it rewrote. It stops
it doing the work again.

## Restart rule

Change the file, restart the server. Patchee reads the config once at `preInit` and keeps an immutable snapshot.
There is no reload command and no config watcher. `/reload` does not re-read it.

The transformer layer reads the same file earlier, at class-load time, because Forge's config does not exist yet.
It reads the same keys, so the file is still the single source of truth, and it also only reads at boot.

## Files Patchee writes

| File | Written by | Backup |
|---|---|---|
| `config/GregTech/Pollution.cfg` | `PollutionPreload`, `PollutionConfigFeature` | timestamped `.bak` |
| `config/GregTech/Client.cfg` | `PollutionPreload`, if the file exists | timestamped `.bak` |
| `config/veinminer/*` | `VeinConfigFeature` | none |

Each writer changes only its own keys and re-reads the file to log what is actually there. Do not hand-edit
`config/veinminer/`; Patchee rewrites it every boot.

## Common keys

| Key | Default | Effect |
|---|---|---|
| `enabled` | `true` | Master switch. |
| `runSelfTest` | `false` | One-shot check on the first tick. |
| `extraDollyClasses` | empty | Extra `TileEntity` classes the Dolly accepts. |
| `veinConfig.blockLimit` | `64` | Blocks per vein. |
| `veinConfig.radius` | `20` | Search radius. |
| `veinConfig.blocks` | sand, red sand, clay, gravel | What may be vein-mined. |
| `lightOverlay.maxLightNormal` | `0` | Light level for the F7 X. Client-side only. |
| `glassBreak.minArmourPieces` | `1` | Armour pieces that count as protected. |

## Pollution

The pollution features never reduce the pollution a server produces and never change what is sent to clients. They
change what a client draws. Hiding fog or dirt uses GregTech's own `Client.cfg` flags (`Pollution Fog`,
`Pollution Dirt`), set only on a client that has Patchee.

A stock client still draws GregTech's smog. That is expected. Do not edit GregTech's packet or lower the numbers in
world data to "fix" it.

## See also

- [Installing on your server](Installing-On-Your-Server) — the first boot.
- [Feature list](Feature-List) — what each switch does.
- [Troubleshooting](Troubleshooting) — a setting that did not take effect.
