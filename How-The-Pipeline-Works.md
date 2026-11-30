# How The Pipeline Works

A feature is data: a descriptor plus an ordered list of steps. A factory wraps those steps in decorators, and a pipeline runs them once at a fixed point in the boot. Nothing waits for a second chance, so a step that does not run at this boot never runs at all.

```
FeatureRegistry  ->  PatchFactory  ->  FeaturePipeline
 ordered list         decorates        runs once
 frozen at end        each step        logs the outcome
```

`FeatureRegistry` holds the features in run order and refuses any registration after `freeze()`, so `features/PatcheeFeatures.java` is the only place a feature is registered. `PatchFactory` wraps each step. `FeaturePipeline` calls the wrapped steps and keeps a last-resort `catch (Throwable)` at DEBUG, so one bad feature cannot take the boot down.

## What a Feature is

`core/Feature.java` is the interface. Most of its methods exist so the operator gets a useful line:

| Method | What it feeds |
|---|---|
| `id()` | The log prefix, the banner field name and the lookup key. |
| `configKey()` | The key in `config/patchee.cfg`. |
| `defaultEnabled()` | The value when the key is absent. |
| `description()` | The comment written above the key. |
| `disabledMessage()` | The INFO line when the switch is off. |
| `failureMessage()` | The ERROR line when a step throws. |
| `targetClass()` | A class whose presence gates the feature, or `null`. |
| `missingTargetMessage()` | The INFO line when that class is absent. |
| `steps()` | The work, in order. |
| `early()` | `false` by default; `true` runs it at `preInit`. |

A step is one function, `Outcome run(PatchContext ctx) throws Exception`, and it holds no state of its own. Everything it needs comes from the context: the logger, the `Toggles` snapshot, the policies, the reflection helper and the game's `config/` directory.

Only `VeinConfigFeature` returns `early() == true`. It writes VeinMiner's config files, and VeinMiner reads them in its own `preInit`, so a `postInit` step would come too late. The `before:VeinMiner` dependency in `Patchee.java` makes Patchee's `preInit` run first.

## Decorators, inside out

Each enabled feature is built in this order:

```
Steps.sequence(feature.steps())
  -> failSoft        catches Throwable, reports, returns FAILED
  -> requiresTarget  only when targetClass() != null; absent means SKIPPED
  -> logged          start and result lines at DEBUG only
```

The target gate sits outside fail-soft on purpose. An absent mod is a quiet skip with one INFO line; it is not an exception that got caught. An empty step list becomes `Steps.noop()`, so a single-step feature is still a list. A feature with its switch off contributes one step that logs `disabledMessage()` and returns `SKIPPED`.

## Policies and outcomes

`core/policy/` has two interfaces and the two standard instances in `Policies.java`. A feature never sees them; only the decorators call them. `FAIL_LOG_ERROR_CONTINUE` logs one ERROR line with the throwable and carries on, and `QUIET_SKIP_INFO` logs one INFO line and skips. That split is what makes a missing mod read as normal and a changed shape read as loud.

`APPLIED` means the target changed. `SKIPPED` means nothing was done on purpose: the target is absent, the switch is off, or the work was already done. `FAILED` means the job could not be done, and the failure was already reported, so the boot continues.

## Lifecycle hooks

| Hook | What happens |
|---|---|
| `preInit` | Load config, snapshot `Toggles`, build the context, build both pipelines, log the banner, then run the early pipeline. |
| `postInit` | Master switch off means one INFO line and stop. On means the normal pipeline runs. |
| `serverStarted` | VeinConfig re-reads VeinMiner's live state; the self-test is scheduled if asked. |

The early gate is narrow:

```java
if (FMLCommonHandler.instance().getSide() == Side.SERVER && toggles.masterEnabled()) {
    earlyPipeline.run(context);
}
```

`build` and `buildEarly` are disjoint: `early()` sends a feature to exactly one of them. The self-test needs the master switch and `runSelfTest`, and each check then guards itself.

## Why the order is frozen

Order is the run order, read by the pipeline sequence, the banner fields and the config key order. Registering at the end means a new key appears after the ones already in an operator's file, and the banner grows by one field. A reorder changes the log layout and the config layout for every server, which is a documentation change at minimum and usually a bad idea.

Inside a feature, add a step where you want it to run and keep it small: one decision, one effect. `sequence` stops on `FAILED` and carries on past `SKIPPED`, so a later step can still report after an earlier one did nothing.
