# Config And Toggles

A feature never touches `Config.java` to get its switch. It supplies its key name, its default and the comment above it, and the config writer builds the entry: `feature.configKey()`, `feature.defaultEnabled()` and `feature.description()`. The master switch is the literal `enabled`, with `MASTER_COMMENT`.

`Config.synchronizeConfiguration(configFile, registry)` opens the file, reads `enabled`, loops the registry reading each key with its default and comment, reads the advanced values, then publishes a new snapshot. Adding a feature adds its key with no edit here, so those three methods live on `core/Feature.java`.

## One category, flat keys

Everything sits in `Configuration.CATEGORY_GENERAL`. Keys are flat: `enableDollyFix`, `enableTeamChunkCap`, `veinConfig.blockLimit`. A dot is part of the name, not a sub-section, so there is no `veinConfig` block to find.

```cfg
general {
    B:enabled=true
    B:enableDollyFix=true
    I:veinConfig.blockLimit=64
}
```

A key added by a newer version is appended with its default. Values already in the file stay as they are.

## The snapshot

`Config` holds mutable statics only because Forge config is conventionally static. After every load it builds a new `Snapshot` and replaces the static `toggles`, so the object the pipeline sees never changes underneath it.

`core/Toggles.java` is immutable. It carries the master switch, a map of feature id to switch where an unknown id is off, the self-test switch, and the typed values: `extraDollyClasses`, `veinBlockLimit`, `veinRadius`, `veinBlocks`, `veinExtraTools`, `lightOverlayMaxNormal` and `glassBreakMinArmourPieces`.

`Config.toggles()` is read once in `CommonProxy.preInit`, and from there the snapshot travels inside `PatchContext`. A feature reads `ctx.toggles()`, never a static, so it cannot see a half-loaded config, a test can build a snapshot without Forge, and there is nothing to reload.

## The early reader

A transformer runs when a class loads, before Forge's `Configuration` exists and before `preInit` builds `Toggles`. It can use neither, so each transformer that needs a switch opens the file itself:

```java
new File(new File(System.getProperty("user.dir", "."), "config"), "patchee.cfg")
```

`LightOverlaySettings.read()` and `TeamChunkCapSettings.read()` are the plain cases, and `ChestplateFlightSettings` and `FinalCastleBreakSettings` do the same job for their patches. `PollutionPreload` is earlier still: it runs from `FMLPlugin.injectData` before any class loads, and reads through `PollutionSwitches.read()`.

Read `B:` and `I:` lines, ignore comments and unknown keys, fall back to the documented default, and never throw. A malformed file is a default value and at most one log line. `TeamChunkCapSettings` also accepts the retired `teamChunkCap.maxClaimChunks` and `maxLoadedChunks` keys and ignores them, so an old file still loads. A new value still needs a restart, because the reader runs once.

## Naming and clamping

Feature switches use camelCase with an `enable` prefix, and advanced keys use a dotted scope. Add a key; never rename one, because the name is what an operator's file already contains. A removed key stays parseable and ignored. Every switch defaults to `true`, and a default is never changed quietly.

Ranges are clamped by the consumer, in one place, close to the decision. `glassBreak.minArmourPieces` is clamped to `0..4` by `GlassBreakPolicy.clampMinArmourPieces`, not by the config reader, so the file stores what you wrote and the rule decides what it means. Test the boundary, and never throw on an out-of-range value.

## Files Patchee rewrites

Some files belong to other mods, and Patchee writes only its own lines in them. `config/GregTech/Pollution.cfg` and `config/GregTech/Client.cfg` are written by `PollutionPreload` with a timestamped `.bak` each, and `Client.cfg` is written again by `PollutionVisualsFeature` at `postInit`. `config/veinminer/general.cfg` and `tools-and-blocks.json` are generated in full on every boot by `VeinConfigFeature`, with no backup, so a hand edit there does not survive.

GregTech reads `Pollution.cfg` in its own coremod before Patchee's `injectData`, so the file change lands on the next boot and the in-memory pass fixes the current one.
