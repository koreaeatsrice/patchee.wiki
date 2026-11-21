# Config and toggles

For an implementer wiring a new switch into Patchee.

Deeper: [docs/internals/CONFIG-AND-TOGGLES.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/internals/CONFIG-AND-TOGGLES.md).

This page is the inside view: how a key is made, read and snapshotted. The owner-facing walkthrough is on [[Configuration]]. Every key and default is listed there and in the repo's `docs/SETTINGS.md`.

## How a feature becomes a key

A feature does not edit `Config.java`. It answers three questions, and `Config` writes the key from the answers (`Config.java:100-145`).

| Piece of the file | Comes from | Read at |
|---|---|---|
| key name | `feature.configKey()` | `Config.java:114` |
| default value | `feature.defaultEnabled()` | `Config.java:114` |
| comment line | `feature.description()` | `Config.java:114` |
| master switch | the literal `enabled`, with `MASTER_COMMENT` | `Config.java` |

`Config.synchronizeConfiguration(configFile, registry)` does five things:

1. opens the `Configuration` and loads it;
2. reads `enabled`;
3. loops the registered features and reads each key with its default and comment;
4. reads the advanced values with their comment constants;
5. builds and publishes a new snapshot.

So adding a feature adds its key with no edit to `Config.java`. That is the point of the interface: `configKey()`, `defaultEnabled()` and `description()` sit on `core/Feature.java:20-26`.

## One category, flat keys

There is one category, `Configuration.CATEGORY_GENERAL` (`Config.java:36`). Every key sits in it.

Keys are flat. Examples: `enableDollyFix`, `enableTeamChunkCap`, `veinConfig.blockLimit`. A dot in a key is part of the name, not a sub-section.

```cfg
general {
    B:enabled=true
    B:enableDollyFix=true
    I:veinConfig.blockLimit=64
}
```

A new key is appended with its default. Existing values are left alone.

## The snapshot

`Config` holds mutable statics only because Forge config is conventionally static. After every load it builds a new `Snapshot` and replaces the static `toggles` (`Config.java:139`).

`Toggles` (`core/Toggles.java`) is immutable. It carries:

- the master switch;
- a map of feature id to switch — an unknown id is off;
- the self-test switch;
- the typed advanced values (`extraDollyClasses`, `veinBlockLimit`, `veinRadius`, `veinBlocks`, `veinExtraTools`, `lightOverlayMaxNormal`, `glassBreakMinArmourPieces`).

`Config.toggles()` is called once in `CommonProxy.preInit` (`CommonProxy.java:44-45`). The snapshot then travels to the pipeline inside `PatchContext` (`core/PatchContext.java:25`), and each feature reads `ctx.toggles()`.

Why the pipeline takes it as a parameter:

- a feature cannot see a half-loaded config;
- a test can build a snapshot without Forge;
- a reload has no meaning unless the snapshot is rebuilt, and Patchee has no reload.

Do not add a static getter that features call. Pass the snapshot.

## Why transformers bypass it

A transformer runs when a class loads. That is before Forge's `Configuration` exists, and before `preInit` builds `Toggles`. It can use neither.

So each transformer that needs a switch opens `config/patchee.cfg` itself, at class load:

```java
new File(new File(System.getProperty("user.dir", "."), "config"), "patchee.cfg")
```

These classes do it:

| Settings class | Used by |
|---|---|
| `LightOverlaySettings.read()` | `LightOverlayTransformer` |
| `TeamChunkCapSettings.read()` | `TeamChunkCapTransformer` |
| `ChestplateFlightSettings.read()` | `ChestplateFlightTransformer`, `GraviSuiteFlightTransformer` |
| `FinalCastleBreakSettings.read()` | `FinalCastleBreakTransformer` |

`PollutionPreload` is earlier still: it runs from `FMLPlugin.injectData`, before any class load, and reads through `PollutionSwitches.read()`.

The reader rules: read `B:` and `I:` lines, ignore comments and unknown keys, fall back to the documented default, never throw. A malformed file is a default value and at most one log line. `TeamChunkCapSettings` also accepts the old `teamChunkCap.maxClaimChunks` and `maxLoadedChunks` keys and ignores them, so an old file does not fail.

A new value still needs a restart. The early reader runs once, when the class loads.

## Naming rules

| Rule | Why |
|---|---|
| Feature keys use camelCase with the `enable` prefix: `enableMattockFix`. | The banner and `docs/SETTINGS.md` use this shape. |
| Advanced keys use a dotted scope: `veinConfig.radius`, `glassBreak.minArmourPieces`. | Groups related values without adding a category. |
| Add a key; never rename one. | Names are user-facing. A rename silently drops a setting. |
| A removed key stays parseable and ignored. | An old file must still load. |
| `docs/SETTINGS.md` is authoritative. | Operators and CI grep the names. |
| Every per-feature switch defaults to `true`. | Patchee ships its fixes on. |
| Never change a default silently. | Say it in the PR and in `docs/SETTINGS.md`. |

`AGENTS.md:58-59` has the short version: names, defaults and comments in `config/patchee.cfg` are user-facing; add a key, do not rename one.

Clamping is not a naming rule, but it belongs here. A key with a range is stored as written and clamped by the consumer, in one place, close to the decision. `glassBreak.minArmourPieces` is clamped to `0..4` by `GlassBreakPolicy.clampMinArmourPieces`, called from `GlassBreak.java:104`, not by the reader. Test the boundary. Never throw on an out-of-range value.

## Checklist for adding a toggle

1. Add `configKey()`, `defaultEnabled()` and `description()` to the feature. No edit to `Config.java`.
2. If the switch belongs to an existing feature, reuse its key instead of adding a second one.
3. Add the row to `docs/SETTINGS.md`: key, default, and when to change it.
4. Add self-test coverage if the behaviour can be checked on a live object. See [[Self-Test]].
5. Do not change an existing log line to mention the key. Operators grep those lines. If a line must change, the PR is about that line.
6. If a transformer needs the value, add a `*Settings` reader with the same key constant, so the two readers cannot drift.
7. Add a unit test for the parse, and for the clamp if the value has a range.

## Files Patchee rewrites

Patchee writes three config surfaces, and only its own lines in them. It never rewrites a whole file from a template.

| File | Writer | Backup kept |
|---|---|---|
| `config/GregTech/Pollution.cfg` | `PollutionPreload`, from the coremod's `injectData` | Yes, a timestamped `.bak` |
| `config/GregTech/Client.cfg` | `PollutionPreload` if the file already exists, and `PollutionVisualsFeature` at `postInit` | Yes, a timestamped `.bak` |
| `config/veinminer/general.cfg` and `tools-and-blocks.json` | `VeinConfigFeature` | No. Both files are generated in full on every boot |

Two consequences. GregTech reads `Pollution.cfg` in its own coremod, before Patchee's `injectData`, so the file change lands on the next boot and the `postInit` pass fixes the current one. And `config/veinminer/` has no `.bak`, so a rollback leaves the last Patchee-written values in place.

## See also
[[Configuration]] · [[GTNH-Gotchas]]
