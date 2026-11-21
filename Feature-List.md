# Feature List

For a player or owner who wants every fix on one line.

Deeper: [docs/FEATURES.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/FEATURES.md) for the full behaviour, and [docs/SETTINGS.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/SETTINGS.md) for every key, default and caveat.

Patchee is a server-side mod for GT:NH on Minecraft 1.7.10. It changes other mods at load time. It does not edit their jars. It has 17 features. Each one has its own switch in `config/patchee.cfg`, plus a master switch `enabled`. Every switch defaults to `true`.

## All 17 features

| Feature | Switch | Side | One line |
|---|---|---|---|
| JABBA Dolly | `enableDollyFix` | server | The Dolly picks up bee houses with the bees inside. |
| Tinkers' mattock | `enableMattockFix` | both, optional client | The mattock digs sand and snow at shovel speed, drops included. |
| GregTech tanks and chests | `enableSuperTankFix` | both, optional client | No debuffs on a client that runs Patchee; a stock client keeps GregTech's own and its timer. |
| Glass cuts | `enableGlassBreakFix` | server | Chisel's Transparent Technical Block never cuts; real glass still does. |
| VeinMiner | `enableVeinConfig` | server | Only sand, clay and gravel vein-mine, 64 blocks at most. |
| NEI F7 overlay | `enableLightOverlayTweak` | client-only | F7 marks only pitch-dark blocks, not NEI's fixed levels. |
| Aurora break | `enableAuroraBreak` | both, optional client | Aurora blocks break in 10 ticks after the Snow Queen. |
| Arctic fur break | `enableArcticFurBreak` | both, optional client | Shears cut arctic fur in 5 ticks, for anyone. |
| Team chunk cap | `enableTeamChunkCap` | server | A team gets its best member's own chunk limit, never the sum. |
| Pollution visuals | `enablePollutionNoVisuals` | both, optional client | A client with Patchee hides smog, fog, particles and plant tints. |
| Final Castle break | `enableFinalCastleBreak` | both, optional client | Castle bricks and thorns break in 10 ticks; thorns stay broken. |
| Enriched fertilizer | `enableEnrichedFertilizerRecipe` | both, optional client | The old recipe works again: 4 fertilizer into 1000 L enriched. |
| Fish Trap moves | `enableFishTrapMoves` | both, optional client | The sorter's move hotkeys work in the Fish Trap GUI. |
| Chestplate hover lift | `enableChestplateHoverLift` | both | Hover rises and sinks at the speed it already flies sideways. |
| Chestplate hold altitude | `enableChestplateHoldAltitude` | both | Sneak plus jump holds your height instead of moving. |
| Chestplate ground guard | `enableChestplateGroundGuard` | both | Standing on the ground with hover on is not flying. |
| Pollution settings | `enablePollutionNoNegatives` | both | Pollution still builds, but no effect limit is ever reached. |

## Sides, in plain words

- **server** — the server jar does the whole job. A stock client needs nothing, and sees the real result.
- **both, optional client** — the server half is required and does the real work. A client copy only makes your own screen match it. Without it you keep the old look or the old feel.
- **client-only** — nothing happens on a server. Only a client that runs Patchee is affected.

The full side rules are on [[Client-And-Server-Sides]].

## Inventory and digging

The Dolly moves Forestry apiaries, Gendustry industrial apiaries and MagicBees magic apiaries with the bees inside. Natural world hives and the big Alveary are left out on purpose. The mattock digs sand and snow like a shovel. The drops are server-side, so they arrive either way. The speed is measured on the client, so a stock client keeps the old slow speed. The Fish Trap works with InventoryBogoSorter: space, alt, ctrl and middle-click all do something useful. Only the sort click needs a client copy.

## Tanks and armour

Carrying a filled GregTech Super Tank or Super Chest gives hunger, slow legs, slow mining and weakness. Patchee clears them on a client that runs Patchee. A stock client is never touched: it keeps GregTech's own debuff, which fades on GregTech's timer after the tank is put down, up to ten minutes. An empty one never gave effects. Breaking real glass still cuts a player with no armour. Chisel's Transparent Technical Block is metal, not glass, so it never cuts anyone. The armour threshold is `glassBreak.minArmourPieces`, default `1`, clamped to `0..4`.

## Pollution and light

The pollution fix has two halves. `enablePollutionNoNegatives` rewrites `config/GregTech/Pollution.cfg` so the four effect limits sit at 2147483647. Pollution still builds and fades, but nothing comes of it. `enablePollutionNoVisuals` is the client half: it turns GregTech's smog, fog shift, particles and grass, leaf, water and flower tints off on a client that runs Patchee. NEI's F7 overlay is the only client-only fix. It marks only pitch-dark blocks.

## Team limits and Twilight Forest

ServerUtilities adds every member's limit together, so four players get 6000 claimed and 2000 loaded chunks. Patchee gives the team its best member's own per-rank limit instead: one player's 1500 / 500. An admin keeps higher numbers. A player alone is not affected. In Twilight Forest, killing the Snow Queen unlocks the faster break. Aurora blocks, Weathered Deadrock and the whole Final Castle set then break in at most 10 ticks. Castle bricks stop draining the pickaxe 16 times as fast, and the thorn wall stays broken. All of it is a floor, never a slowdown, and it also works inside microblocks, shapes, covers and tiles.

The switches all sit in one file: `<server folder>/config/patchee.cfg`. It appears after the first start. Change a value, not a name, then restart the server. Patchee reads the file once at `preInit` and keeps that snapshot. A `/reload` does not re-read it.

## Two rules that never change

1. The real pollution number is always sent. No packet, limit or delay is ever added. Smog is hidden on the client only.
2. A stock client can join. Patchee registers no network channel and no packet, and a build that needs the jar on the client is rejected by policy.

## What it does not do

It does not add blocks, items or recipes of its own. It does not edit another mod's jar on disk. It does not change the pollution packet, and it never lowers pollution on the server. When a patched mod is missing or has changed shape, that one fix skips and writes a log line. The server still starts.

## See also
[[Configuration]] · [[Client-Is-Optional]]
