# Feature list

For a player or owner who wants the one-line version. The full detail, including limits and edge cases, is
[FEATURES.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/FEATURES.md); every key is
[SETTINGS.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/SETTINGS.md).

| Feature | Switch | Side | One line |
|---|---|---|---|
| JABBA Dolly | `enableDollyFix` | server | The Dolly accepts Forestry, Gendustry and MagicBees apiaries with the bees inside. |
| Tinkers' mattock | `enableMattockFix` | server | The mattock digs sand and snow at shovel speed, with drops. |
| GregTech tanks | `enableSuperTankFix` | server | Carrying a filled Super Tank or Chest gives no debuffs. |
| Glass cuts | `enableGlassBreakFix` | server | Chisel's metal-mesh block is not glass; real glass still cuts an unarmoured player. |
| VeinMiner | `enableVeinConfig` | server | Only sand, clay and gravel vein-mine, 64 blocks at most. |
| NEI F7 overlay | `enableLightOverlayTweak` | client | F7 marks only pitch-dark blocks. |
| Twilight Forest breaks | `enableAuroraBreak`, `enableArcticFurBreak`, `enableFinalCastleBreak` | both, optional client | Aurora, deadrock, castle and thorns break at a 10-tick floor; shears cut fur in 5 ticks. |
| ServerUtilities team cap | `enableTeamChunkCap` | server | A team gets its best member's chunk limit, not the sum. |
| Pollution visuals | `enablePollutionNoVisuals` | client | Hides GregTech's fog, dirt and block tints on a client that has Patchee. |
| Pollution settings | `enablePollutionNoNegatives` | server + client | Pollution still builds up; its effects never trigger. |
| Enriched fertilizer | `enableEnrichedFertilizerRecipe` | server | Adds the 4 fertilizer + 1000 L recipe in the Chemical Reactor and LCR. |
| Fish Trap | `enableFishTrapMoves` | both, optional client | Move hotkeys from the server jar; middle-click sorting needs the client jar. |
| IC2 and GraviSuite jetpacks | `enableChestplateHoverLift`, `enableChestplateHoldAltitude`, `enableChestplateGroundGuard` | both, optional client | Hover lift, hold altitude, and a ground guard for the jetpacks. |

## Two facts that apply to the whole list

- **The server always sends the real pollution number.** No setting changes that, and Patchee never edits
  `GTPacketPollution`.
- **A stock client can join.** Client-side rows only change what a player sees or feels; without the jar that
  player keeps the stock behaviour.

## When a feature is off

The feature logs its disabled line and skips. Nothing it did in an earlier boot is undone: a config file it rewrote
stays rewritten, and a list it extended stays extended for that boot. Restart after changing a switch; there is no
reload.

## How to check one armed

Search `logs/latest.log` for the bracketed feature name. A line with `armed` means it found its target and ran. A
line with `not installed` means the mod is absent. A line with `failed` means the other mod changed shape and
Patchee left it alone.

## See also

- [Configuration](Configuration) — the file and the restart rule.
- [Client Is Optional](Client-Is-Optional) — what a client copy adds.
- [Troubleshooting](Troubleshooting) — when a feature does not arm.
