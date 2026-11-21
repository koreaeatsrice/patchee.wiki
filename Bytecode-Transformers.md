# Bytecode transformers

For an implementer working in `asm/` who has to change a class she does not own.

Deeper: [docs/internals/TRANSFORMERS.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/internals/TRANSFORMERS.md).

A transformer runs inside the class loader, on bytes from another mod's jar, before the game is up. It
gets one chance. If it is wrong, the class fails to load and the server does not start.

## The coremod entry

`asm/FMLPlugin.java` is the `IFMLLoadingPlugin`. It does five things:

- declares `@IFMLLoadingPlugin.MCVersion("1.7.10")` and
  `@IFMLLoadingPlugin.TransformerExclusions({ "com.jointspaceforce.patchee." })` (`FMLPlugin.java:43-44`),
  so Patchee's own classes never pass through its transformers;
- returns six transformer class names (`FMLPlugin.java:48-55`);
- returns `null` from `getModContainerClass`, `getSetupClass` and `getAccessTransformerClass`
  (`FMLPlugin.java:58-65`, `:89-91`);
- runs `PollutionPreload.run(gameDirectory)` from `injectData` (`FMLPlugin.java:68-86`);
- has no coremod config file. Each transformer rejects every class except its target with a string
  comparison.

The built jar names the entry in its manifest: `FMLCorePlugin: com.jointspaceforce.patchee.asm.FMLPlugin`.

## The six

| Transformer | Target class | Target method | Sites | What changes |
|---|---|---|---|---|
| `asm.LightOverlayTransformer` | `codechicken.nei.WorldOverlayRenderer` | `getSpawnMode` | 2 | Two comparison constants. No call injected, so the stack map frames stay valid. |
| `asm.TeamChunkCapTransformer` | `serverutils.data.ServerUtilitiesTeamData` | `getMaxClaimChunks`, `getMaxChunkloaderChunks` | 4 | The return sites. Injects `ALOAD_0 / SWAP / INVOKESTATIC` per site, so a team gets its best member's own limit. |
| `asm.FinalCastleBreakTransformer` | `twilightforest.block.BlockTFCastleBlock`, `twilightforest.block.BlockTFThorns` | `harvestBlock`, `removedByPlayer` | 3 | Re-points the castle's `Item.onBlockDestroyed` call and the two thorn burst calls to Patchee hooks. |
| `asm.ChestplateFlightTransformer` | `ic2.core.item.armor.ItemArmorQuantumSuit` | `useJetpack` | 2 | Rewrites the hover jump clamp, adds a descent store, a hold-altitude branch and a ground guard. |
| `asm.GraviSuiteFlightTransformer` | `gravisuite.ItemAdvancedJetPack` | `useJetpack` | 1 | The same three flight edits for GraviSuite's jetpack. |
| `asm.HandshakeModListTransformer` | `cpw.mods.fml.common.network.handshake.FMLHandshakeServerState$2` | `accept` | 1 | Inserts one call to `SuperTankHandshake.observe` at the method entry, so FML's HELLO handler records which clients listed `patchee`. Frames kept; `COMPUTE_MAXS`. |

Site constants: `LightOverlayPatch.SITE_COUNT = 2`; `TeamChunkCapPatch.SITE_COUNT = SITES_PER_METHOD * 2`
with `SITES_PER_METHOD = 2`; `FinalCastleBreakPatch` has `1 + 2`; `ChestplateFlightPatch` has
`SITE_COUNT = 1` plus `SNEAK_SITE_COUNT = 1`; `GraviSuiteFlightPatch.SITE_COUNT = 1`; the handshake patch
has one call site, the entry of `accept`.

`GraviSuiteFlightTransformer` has no `Feature` class. It reads the three chestplate switches through
`ChestplateFlightSettings.current()`. So the three `Chestplate*` features are its config and banner
surface, and the banner has no `graviSuite` field.

### The handshake patch

FML reads the joining client's mod list once, in the HELLO state's `accept`, and then keeps no copy. So the
patch adds one call at the top of that method: `SuperTankHandshake.observe`. The hook records, per
connection, whether the list named `patchee`, in a weak map keyed by the Netty `NetworkManager`. Nothing
else changes: the vanilla branch, the message handed on and the state returned are untouched.

A stock client is unaffected because the hook only reads the list. A client without Patchee is recorded
as "no", and an unseen connection also answers "no", so the Super Tank clear never runs for it. The
target is FML's own server-side handler, which a client never loads, so this patch adds no client
requirement and no packet.

## The contract

1. Null input returns `null`.
2. A name that is not the target returns the input bytes unchanged. Check both `transformedName` and
   `name`; the loader can pass either.
3. Wrap the work in `try { ... } catch (Throwable)`. Log ERROR and return the original bytes. A throw
   here takes the game down. The log call is itself wrapped, because logging must not be the reason a
   class fails to load.
4. Read switches straight from `config/patchee.cfg`. Forge's config does not exist yet.
5. Match the exact byte shape. Success: log the site count and return the patched bytes. Already
   patched: return the input. Any other shape: log ERROR and return the original bytes.
6. Be idempotent. A second pass over patched bytes must detect the patch and return the input.
7. Never add, remove or rename a method.

The transformer reads the file by hand, not through Forge:

```java
new File(new File(System.getProperty("user.dir", "."), "config"), "patchee.cfg")
```

The format is `B:key=true` and `I:key=0`, with the documented defaults. The `*Settings` readers and
`Config` must read the same key constants, or the two views drift.

## Why a transformer cannot use Toggles

`Toggles` is a snapshot built in `preInit`. A transformer fires when a class loads, which can be before
any mod's `preInit`. So it cannot read that snapshot. The pattern that works:

- the transformer seeds a static holder from the file;
- the feature's arm step overwrites the holder with the authoritative values.

`TeamChunkCap` does exactly this. A transformer also cannot read the side reliably. Presence of the
target class is the practical signal. Put the side rule in the feature step, never in the transformer.

## The one injected call

The JVM has no `min` instruction. So `TeamChunkCap` cannot clamp a returned int with an opcode. It
injects three instructions per return site instead:

```
ALOAD_0
SWAP
INVOKESTATIC  .../TeamChunkCapHooks.clampClaims(Ljava/lang/Object;I)I
```

`ALOAD_0` pushes the team object, `SWAP` puts it under the int, and the hook returns the capped value.
`getMaxChunkloaderChunks` uses `clampLoads` with the same shape.

That is one of two patches that inject a call into someone else's method; the handshake patch adds
one at the entry of FML's HELLO handler. `FinalCastleBreak` also changes call targets, but it re-points
calls that already exist. `LightOverlay` changes operands only.

## Load order

1. FML finds coremods before it builds mods.
2. `injectData` runs during loading.
3. Transformers are installed and fire as classes load. This is not a lifecycle event.
4. Every mod's `preInit`, then every mod's `postInit`, then server start.

The order between two coremods is not a contract. GregTech reads `config/GregTech/Pollution.cfg` in its
own coremod's static initializer, before Patchee's `injectData`. So Patchee's rewrite lands after the
read and takes effect on the next boot. The `postInit` pass is what fixes the current boot. There is no
earlier hook, so do not try to move the write.

## When a shape changes

A mod update can change a method's byte shape. The matcher then finds nothing, and the patch is silent
unless you assert a count. That is why every layer checks a number:

- `*PatchTest` on synthetic bytes;
- `tools/matcher-check/` on the real jar;
- `./gradlew runServer` so the JVM verifier sees the patched class;
- `SelfTest` on real objects.

A wrong shape must log ERROR, dump what it saw where supported, and leave the class as it ships.

## See also
[[How-The-Pipeline-Works]] · [[GTNH-Gotchas]] · [[Testing]]
