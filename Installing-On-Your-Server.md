# Installing on your server

For a server owner putting Patchee in once, in about two minutes.

Deeper: [docs/guide/GETTING-STARTED.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/guide/GETTING-STARTED.md).

Patchee runs on the server. The server needs the jar; a player joins with a stock client and nothing installed.

## Get the jar

Open the [Releases page](https://github.com/koreaeatsrice/patchee/releases) and take the newest release.

Under **Assets**, click `patchee-<version>.jar`.

Never take a file whose name contains `-dev`. That jar is for programmers and can behave differently.

Do not unzip the jar. A `.jar` is already the finished mod file.

## Stop the server

Stop it before you touch `mods/`. Patchee loads at server start.

## Move the old jar out of the way

If `mods/` already holds a `patchee-*.jar`, move it to `mods/backup/`.

That folder is the convention for a replaced jar. Make it if it is missing.

## Leave exactly one jar in mods/

Put the new `patchee-<version>.jar` in `mods/`.

Two Patchee jars in `mods/` mean FML sees the same modid twice and aborts the boot. There is no "last one wins".

## Start the server

Stop and start the server the way you normally do.

Do not use reload. Patchee loads at server start, so a reload will not pick it up. The repository documents no restart command for your panel; use your own.

## What a good boot prints

Open `logs/latest.log` and search for `patchee`. You should see the banner first:

```
[patchee] Patchee <version> — enabled=true dollyFix=true mattockFix=true superTankFix=true glassBreak=true veinConfig=true pollutionNoNegatives=true lightOverlay=true auroraBreak=true arcticFurBreak=true teamChunkCap=true pollutionVisuals=true finalCastleBreak=true enrichedFertilizerRecipe=true fishTrapMoves=true chestplateHoverLift=true chestplateHoldAltitude=true chestplateGroundGuard=true selfTest=false
```

Then one armed line per fix that found its target, for example:

```
[DollyFix] Dolly now accepts 3 bee-housing class(es)
[MattockFix] mattock shovel materials 3 -> 6 (+3)
[SuperTankFix] armed — carried GT Super Tanks/Chests will not keep their debuffs
[VeinConfig] wrote config/veinminer/general.cfg + tools-and-blocks.json (blocks=4, cap=64, radius=20, autodetect=off)
[TeamChunkCap] armed — a team's limit is its best member's own per-rank limit (member limits are never added up …; switches from config/patchee.cfg)
[GlassBreak] armed - a player wearing 1 or more armour piece(s) is not cut by glass, and Chisel's Transparent Technical Block never cuts; bleeding potion id 121
```

A line naming a missing mod is normal. It means that mod is not in your pack:

```
[VeinConfig] VeinMiner not installed — skipped
[PollutionVisuals] dedicated server - no client renderer, skipped
```

A line that says `failed — … left unchanged` means the other mod changed shape. Patchee stepped aside and the server still starts. See [[Troubleshooting]].

The optional self-test prints one result line per check and a total:

```
[SelfTest] result: 27 passed, 0 failed
```

The total depends on installed mods: 27 with VeinMiner on this pack, 22 without it. A missing mod is a SKIP, never a FAIL.

## First install after a pack update

A pack update replaces `mods/`, so Patchee disappears. Install the newest jar again with the same steps.

Then check the fixes on that pack:

1. Set `B:runSelfTest=true` in `config/patchee.cfg`.
2. Restart and read the `[SelfTest] result:` line in `logs/latest.log`.
3. Set it back to `false`.

The self-test changes nothing in the game. It writes log lines only.

## Undo it

Stop the server. Move the new jar out of `mods/`. Move the old jar back from `mods/backup/`. Start.

If there was no old jar, delete Patchee from `mods/` and restart. Nothing else is undone for you.

Rollback does not undo every file. This table lists what stays behind:

| Left behind | What to do |
|---|---|
| `config/GregTech/Pollution.cfg` | Restore the `.bak` next to it, then restart |
| `config/GregTech/Client.cfg` | Restore the `.bak` next to it, then restart |
| `config/veinminer/general.cfg` and `tools-and-blocks.json` | No `.bak` exists; restore VeinMiner's own defaults by hand |
| `config/patchee.cfg` | Harmless; keep it or delete it |

The `.bak` files are timestamped and sit next to the file they replace.

## Things not to do

- Do not drop a second Patchee jar in `mods/`.
- Do not edit a released jar.
- Do not patch a third-party jar on disk.
- Do not copy a `-dev` jar to a live server.
- Do not build on the server. Take the plain jar from the release.
- Do not edit `config/veinminer/` by hand; Patchee rewrites both files in full on every boot.

## See also
[[Configuration]] · [[Troubleshooting]] · [[Feature-List]]
