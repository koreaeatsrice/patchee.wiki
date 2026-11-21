# Troubleshooting

For an owner or a player who has a symptom, not a theory.

Deeper: [docs/guide/TROUBLESHOOTING.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/guide/TROUBLESHOOTING.md).

Find your line in the first column. Do what the last column says.

## Symptom, meaning, action

| What you see | What it means | What to do |
|---|---|---|
| Patchee is not in the in-game mod list | The game did not load the file | Jar is in the **server's** `mods/`, name has no `-dev`, file is a real `.jar` |
| The log says nothing about `patchee` at all | Same as above | Check placement, then start the server fully, not a reload |
| `[VeinConfig] VeinMiner not installed — skipped` | VeinMiner is not in the pack | Nothing. Add VeinMiner if you want vein mining |
| `[GlassBreak] Blood Arsenal is not installed - skipped` | Blood Arsenal is not in the pack | Nothing. The glass fix only applies with that mod |
| `[FishTrapMoves] Pam's HarvestCraft is not installed - Fish Trap moves skipped` | HarvestCraft is missing | Nothing. The Fish Trap checks become SKIP |
| `[PollutionVisuals] dedicated server - no client renderer, skipped` | You are on a dedicated server | Nothing. That step only runs on a client |
| `… failed — … left unchanged` | The other mod changed shape; Patchee stepped aside | Update Patchee to the newest release, then send the log |
| `[VeinConfig] MISMATCH: …` | Patchee wrote the files but VeinMiner's live values differ | Update Patchee; if it persists, send the log |
| The mattock still digs sand slowly | The fix is off, or you are on a stock client | Set `enableMattockFix=true`; for speed a client needs the same jar |
| A carried tank still makes me sick | Stock client: your screen still applies the effects | Set `enableSuperTankFix=true`; install the jar on the client to clear them |
| The Dolly still refuses an apiary | Fix is off, or it is not a supported block | Set `enableDollyFix=true`; only the small bee houses work, not natural hives or the Alveary |
| Smog still drawn on a stock client | Expected: the server sends the real number to every client | Nothing to fix. A player who wants it gone installs the jar |
| Grass or water still tinted on a Patchee client | Only `enablePollutionNoVisuals` empties the tint tables | Set it `true` in that client's cfg and restart the client |
| Two `patchee-…` files in `mods/` | Installed twice; FML sees one modid twice | Delete the older jar. The boot aborts until you do |
| It worked, then a pack update broke it | A pack update replaces `mods/` | Install the newest Patchee again |
| The self-test shows fewer than 27 passes | Mods are missing, so those checks are SKIP | Nothing. A missing mod is a SKIP, never a FAIL |
| A big team still claims more than one member's limit | Rule is off, or ServerUtilities is not installed | Set `enableTeamChunkCap=true` and look for the two `[TeamChunkCap]` lines |
| VeinMiner still mines everything | Fix is off, or you edited `config/veinminer/` by hand | Set `enableVeinConfig=true`, restart, look for `[VeinConfig] wrote …` |
| The sorter hotkeys do nothing in the Fish Trap | Fix is off, or InventoryBogoSorter is missing | Set `enableFishTrapMoves=true`; middle-click sorting needs the jar on the client |
| The server will not start after installing | Wrong file, or the same modid twice | Delete the Patchee jar and start again; the server comes back |

## First three things to check

1. Exactly one `patchee-*.jar` sits in the **server's** `mods/`, and its name has no `-dev`.
2. You started the server fully. A reload does not load Patchee, because it reads its config at `preInit`.
3. `logs/latest.log` contains the banner line, starting `[patchee] Patchee`.

If the banner is there, Patchee loaded. Any problem left is one feature standing down, and the log names the reason.

## Log lines that are normal

These lines mean a mod is absent. They are not errors:

```
[VeinConfig] VeinMiner not installed — skipped
[GlassBreak] Blood Arsenal is not installed - skipped
[FishTrapMoves] Pam's HarvestCraft is not installed - Fish Trap moves skipped
[EnrichedFertilizerRecipe] GregTech is not installed - old recipe skipped
[EnrichedFertilizerRecipe] CropsNH is not installed - old recipe skipped
[PollutionVisuals] dedicated server - no client renderer, skipped
```

A missing mod is an INFO skip. A changed shape is an ERROR line and the target is left untouched. The server always starts.

## When a feature stood down

The line ends `failed — … left unchanged`. Patchee checks the target class against an exact byte shape before it edits anything.

A different build of the other mod changes that shape. Patchee logged ERROR and returned the original bytes, so nothing is half-patched.

Update Patchee to the newest release first. The line names the shape it found, which is what a bug report needs.

## What to send with a bug report

Send these four things, copied not retyped:

1. The jar name in `mods/`, for example `patchee-<version>.jar`.
2. Your GTNH pack version, shown on the game's main menu.
3. About 20 lines of `logs/latest.log` around the word `patchee`. Paste text, not a screenshot.
4. What you did just before it broke.

Open it on the [Issues page](https://github.com/koreaeatsrice/patchee/issues).

## See also
[[Installing-On-Your-Server]] · [[Configuration]] · [[Client-Is-Optional]]
