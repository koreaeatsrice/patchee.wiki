# Bytecode transformers

For an implementer working in `asm/`. The detailed page is
[TRANSFORMERS.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/internals/TRANSFORMERS.md).

## The entry

`asm/FMLPlugin.java` is the coremod. It excludes `com.jointspaceforce.patchee.` from its own transformers, registers
five `IClassTransformer`s, and runs `PollutionPreload` from `injectData`. The built jar declares
`FMLCorePlugin: com.jointspaceforce.patchee.asm.FMLPlugin` in its manifest.

## The five

| Transformer | Target | Sites | Change |
|---|---|---|---|
| `LightOverlay` | NEI `WorldOverlayRenderer` | 2 | Two comparison constants. |
| `TeamChunkCap` | ServerUtilities team data | 4 | Return sites; injects a min call. |
| `FinalCastleBreak` | Twilight Forest castle and thorns | 3 | Re-points call sites. |
| `ChestplateFlight` | IC2 quantum suit | 2 | Hover clamp, descent store, hold branch, ground guard. |
| `GraviSuiteFlight` | GraviSuite jetpack | 1 | The same three flight edits. |

GraviSuite has no `Feature` of its own: it reads the three chestplate switches, so those features are its config
and banner surface.

## The contract

1. Null input returns null.
2. Non-target name returns the input unchanged; check both names the loader passes.
3. Catch `Throwable`, log ERROR, return the original bytes. Never throw out of a transformer.
4. Read settings from `config/patchee.cfg` directly: Forge config does not exist yet.
5. Match the exact shape. Success: log the site count. Already patched: return the input. Wrong shape: log ERROR and
   return the original.
6. Be idempotent.

## What it cannot know

- Forge's `Configuration`, which is created in `preInit`.
- `Toggles`, which is built in `preInit`. A static holder republished by the feature is the workaround, as
  `TeamChunkCap` does.
- That it ran. A class can be present and unpatched; check the site count and a `patchApplied` flag.

## Load order

FML discovers coremods before mods, calls `injectData` during loading, and installs transformers that fire when a
class loads. The order between two coremods is not a contract. GregTech reads its pollution config before Patchee's
`injectData`, so the file write takes effect on the next boot; the postInit pass fixes the current boot.

## Proof

- synthetic bytes in `*PatchTest`;
- `tools/matcher-check/` against the real jar;
- `./gradlew runServer` for the JVM verifier;
- `SelfTest` for the behaviour.

## Adding one

1. `asm/YourTransformer.java` — gate, catch, settings, patch call, site-count log.
2. One line in `FMLPlugin.getASMTransformerClass()`.
3. `features/YourPatch.java` — match, edit, return a state and a count; never throw.
4. `features/YourSettings.java` if the transformer needs a value.
5. A `Feature` for the switch, banner, listener and self-test.
6. A `*PatchTest`, a matcher tool if the jar is available, and a `SelfTest` check.

## See also

- [How the pipeline works](How-The-Pipeline-Works) — the feature half.
- [GTNH gotchas](GTNH-Gotchas) — SRG names and `javap`.
- [Testing](Testing) — the commands.
