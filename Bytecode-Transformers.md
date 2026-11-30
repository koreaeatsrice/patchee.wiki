# Bytecode Transformers

The class loader hands every class to this mod as raw bytes before the game exists, and it gets one attempt. Get it wrong and the class fails to load and the server does not start, so every transformer here is written to hand the original bytes back whenever it is not certain.

## The coremod entry

`asm/FMLPlugin.java` implements `IFMLLoadingPlugin`. It declares `@IFMLLoadingPlugin.MCVersion("1.7.10")` and a `TransformerExclusions` for `com.jointspaceforce.patchee.`, so Patchee's own classes never pass through its own transformers. It returns the transformer class names from `getASMTransformerClass()`, returns `null` from `getModContainerClass()`, `getSetupClass()` and `getAccessTransformerClass()`, and runs `PollutionPreload.run(gameDirectory)` from `injectData`.

There is no coremod config file. Each transformer rejects every class except its target with a string comparison, then matches the exact byte shape it knows.

## What each one patches

| Transformer | Target | Sites | What it changes |
|---|---|---|---|
| `LightOverlayTransformer` | `codechicken.nei.WorldOverlayRenderer` | 2 | Two comparison constants in `getSpawnMode`. No call is injected, so the stack map frames stay valid. |
| `TeamChunkCapTransformer` | `serverutils.data.ServerUtilitiesTeamData` | 4, two per method | The return sites in `getMaxClaimChunks` and `getMaxChunkloaderChunks`, each with an injected clamp call. |
| `FinalCastleBreakTransformer` | `twilightforest.block.BlockTFCastleBlock`, `twilightforest.block.BlockTFThorns` | 3 | Re-points the castle's `Item.onBlockDestroyed` call and the thorn burst call sites to Patchee hooks. |
| `ChestplateFlightTransformer` | `ic2.core.item.armor.ItemArmorQuantumSuit` | 2 total | Rewrites the hover jump clamp, adds a descent store after IC2's own, and adds the hold-altitude branch and the ground guard. |
| `GraviSuiteFlightTransformer` | `gravisuite.ItemAdvancedJetPack` | 1 | The shift+space hold and the ground guard. Its hover speed stays GraviSuite's own 0.2 and -0.2. |
| `HandshakeModListTransformer` | `cpw.mods.fml.common.network.handshake.FMLHandshakeServerState$2` | 1 | One call at the entry of `accept`, so FML's HELLO handler records which clients listed `patchee`. |
| `FishTrapShiftClickTransformer` | `gtPlusPlus.core.container.ContainerFishTrap` | 1, in the method body | Replaces `transferStackInSlot` with a call to the Patchee hook, because GT++'s own body never calls `mergeItemStack` and does nothing. Gated at class load by `enableGtppFishTrap`. |

`GraviSuiteFlightTransformer` has no `Feature` class of its own. It reads the three chestplate switches through `ChestplateFlightSettings.current()`, so the three `Chestplate*Feature` classes are its config and banner surface, and the banner has no `graviSuite` field.

## The handshake patch

FML reads the joining client's mod list once, in the HELLO state's `accept`, and keeps no copy afterwards. The patch inserts `SuperTankHandshake.observe(ctx, message)` at the top of that method, and the hook records one boolean per connection in a weak map keyed by the Netty `NetworkManager`, so the entry dies with the connection.

Nothing else in the method changes: the vanilla branch, the message handed on and the state returned are untouched. A client without Patchee is recorded as absent, and a connection never seen also answers absent, so the tank clear does not run for it and GregTech's own debuff and timer stand.

The target is FML's server-side handler. A dedicated server runs it for each joining client; on a client the class only exists for the integrated server. The patch adds no client requirement and no packet.

## The contract

Every transformer follows the same six steps, and the order matters:

1. A null input returns `null`.
2. A name that is not the target returns the input unchanged. Check both `transformedName` and `name`, because the loader can pass either.
3. Wrap the work in `try { ... } catch (Throwable)`. Log ERROR and return the original bytes; a throw here takes the game down. Wrap the logging call too, so logging cannot be the reason a class fails.
4. Read the switches from `config/patchee.cfg` directly. Forge's config does not exist yet.
5. Match the exact shape. On a match, log the site count and return the patched bytes. On already-patched input, return it unchanged. On anything else, log ERROR, dump what was seen where the patch supports it, and return the original bytes.
6. Be idempotent. A second pass over patched bytes has to detect the patch and return the input.

No transformer adds, removes or renames a method. `LightOverlay` changes operands. `TeamChunkCap` injects three instructions per return site and leaves the class's own frames alone. `FinalCastleBreak` re-points calls that already exist. The two flight patches replace or append stores and add one guarded branch.

## What a transformer cannot see

Forge's `Configuration` and `Toggles` are both built in `preInit`, long after a class loads, so `LightOverlaySettings`, `TeamChunkCapSettings`, `ChestplateFlightSettings` and `FinalCastleBreakSettings` parse the cfg file themselves. The pattern that works is a static holder: the transformer seeds it from the file, and the feature's arm step overwrites it with the authoritative value, which is what `TeamChunkCap` does.

The side is not reliable at class-load time either. Presence of the target class is the practical signal; any side rule belongs in the feature step.

## The one injected call

The JVM has no `min` instruction, so a returned int cannot be clamped with an opcode. `TeamChunkCap` injects three instructions at each return site instead:

```
ALOAD_0
SWAP
INVOKESTATIC  .../TeamChunkCapHooks.clampClaims(Ljava/lang/Object;I)I
```

`ALOAD_0` pushes the team object, `SWAP` puts it under the int, and the hook returns the capped value. `getMaxChunkloaderChunks` uses `clampLoads` with the same shape.

## Load order

FML discovers coremods before it constructs mods, and the transformers fire as classes load rather than at a lifecycle event. The order between two coremods is not a contract, and it has already mattered once: GregTech reads its pollution cfg in its own coremod, before Patchee's `injectData` runs. [[GTNH-Gotchas]] has that case in full.

## When a shape changes

A mod update changes the bytecode and the matcher stops firing. That is quiet by design, so the patch test on synthetic bytes, the matcher tool on the real jar, the dev-server verifier and the self-test all assert a count. A wrong shape logs ERROR and leaves the class as it ships.
