# Feature List

Each fix has its own switch in `config/patchee.cfg`, and each ships on. The switch name is the key you will edit, spelled exactly as it appears in the file.

| Switch | Where it runs | What it changes |
|---|---|---|
| `enableDollyFix` | server | The Dolly picks up Forestry, Gendustry and MagicBees bee houses with the bees inside. |
| `enableMattockFix` | both, client optional | The mattock digs sand and snow at shovel speed. The drops are server-side; the speed is measured by the client. |
| `enableSuperTankFix` | both, client optional | Carrying a filled Super Tank or Super Chest gives no hunger, slow legs, slow mining or weakness. The server clears them only for a client whose handshake listed `patchee`. |
| `enableGlassBreakFix` | server | Chisel's metal-mesh Transparent Technical Block stops cutting. Real glass still cuts a player with no armour, and `glassBreak.minArmourPieces` sets the threshold. |
| `enableVeinConfig` | server | Sand, clay and gravel only, 64 blocks per vein. The settings are rewritten at every start. |
| `enableLightOverlayTweak` | client only | NEI's F7 overlay marks only pitch-dark blocks. |
| `enableAuroraBreak` | both, client optional | After the Snow Queen, aurora blocks break in at most 10 ticks and the Tinkers' hammer area-mines them. |
| `enableGreenscreenHammer` | both, client optional | Lapis Caelestis becomes pickaxe-harvestable, so the Tinkers' hammer's 3x3 works on it. |
| `enableArcticFurBreak` | both, client optional | Shears cut arctic fur in at most 5 ticks. Without shears nothing changes. |
| `enableTeamChunkCap` | server | A ServerUtilities team gets its best member's own chunk limit, never the sum. |
| `enablePollutionNoVisuals` | client only | GregTech's smog, fog, particles and plant, grass and water tints are not drawn. |
| `enableFinalCastleBreak` | both, client optional | After the Snow Queen, the castle set and thorns break in 10 ticks. On the server, bricks stop draining pickaxes 16x and the thorn wall stays broken. |
| `enableEnrichedFertilizerRecipe` | both, client optional | An extra recipe: 4 fertilizer plus 1000 L fertilizer liquid makes 1000 L enriched fertilizer. |
| `enablePollutionNoNegatives` | both | Pollution builds and fades, but the four effect limits sit at 2147483647, so no threshold is reached. |
| `enableFishTrapMoves` | both, client optional | The sorter hotkeys work in the HarvestCraft Fish Trap; middle-click sorting needs the client copy. |
| `enableGtppFishTrap` | server | GT++'s Fish Trap drains on a plain shift-click and registers with the sorter. |
| `enableChestplateHoverLift` | both, client optional | The IC2 Quantum Chestplate rises and sinks at 0.2875 blocks a tick. |
| `enableChestplateHoldAltitude` | both, client optional | Sneak plus jump holds your height. |
| `enableChestplateGroundGuard` | both, client optional | Standing on the ground with hover on is not flying. |

"Server" rows work with a stock client. "Both, client optional" rows work on the server too, and the client copy only changes what you see. "Client only" rows never touch the server.

Side rules are on [[Client-And-Server-Sides]], and every key and default is on [[Configuration]].

## What it does not do

It doesn't add blocks or items of its own, and the one recipe it adds is listed above. It doesn't edit another mod's jar on disk. It does not lower pollution on the server and never touches the pollution packet. When a patched mod is missing or has changed shape, that fix skips and writes a line, and the server still starts.
