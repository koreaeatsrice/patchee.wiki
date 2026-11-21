# How the pipeline works

For an implementer reading `core/` who needs to know what runs and when.

Deeper: [docs/internals/PIPELINE.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/internals/PIPELINE.md).

A feature is data. A factory turns that data into steps. A pipeline runs the steps once, at a fixed
point in the boot. Nothing is dynamic.

## The shape

```
FeatureRegistry  ──>  PatchFactory  ──>  FeaturePipeline
  ordered list        decorates            runs once
  frozen at end       each step            logs the outcome
```

- `FeatureRegistry` holds 17 features in run order and freezes (`features/PatcheeFeatures.java:18-35`).
- `PatchFactory` wraps each step in decorators (`core/PatchFactory.java:74-96`).
- `FeaturePipeline` calls the wrapped steps and never lets one kill the boot
  (`core/FeaturePipeline.java:23`).

## What a Feature is

A descriptor plus an ordered list of `Step`s (`core/Feature.java:14`).

| Method | Used for |
|---|---|
| `id()` | Log prefix, banner field name, lookup key |
| `configKey()` | The key in `config/patchee.cfg` |
| `defaultEnabled()` | Value when the key is absent |
| `description()` | The comment written into the config file |
| `disabledMessage()` | INFO line when the switch is off |
| `failureMessage()` | ERROR line when a step throws |
| `targetClass()` | A class whose presence gates the feature, or `null` |
| `missingTargetMessage()` | INFO line when that class is absent |
| `steps()` | The work, in order |
| `early()` | `false` by default; `true` means run at `preInit` |

A `Step` is one function: `Outcome run(PatchContext ctx) throws Exception`. A step holds no state. It
reads everything from the context.

Only `VeinConfigFeature` returns `early() == true`. It writes VeinMiner's config files, and VeinMiner
reads them in its own `preInit`. A `postInit` step would be too late.

## Decorator order

`PatchFactory` builds each enabled feature from the inside out:

```
Steps.sequence(feature.steps())
  -> failSoft          catches Throwable -> FAILED, reports a line
  -> requiresTarget    only when targetClass() != null; absent -> SKIPPED
  -> logged            start and result lines at DEBUG only
```

| Decorator | What it does | Why it sits there |
|---|---|---|
| `failSoft` | Catches `Throwable`, calls the failure policy, returns `FAILED` | A step should not need its own catch (`StepDecorators.java:23-36`) |
| `requiresTarget` | Probes for the class, calls the missing-target policy, returns `SKIPPED` | Outside fail-soft, so an absent mod is a quiet skip, not a caught error (`:60-72`) |
| `logged` | Logs start and result at DEBUG | A production log does not grow because a step ran (`:39-55`) |

An empty step list becomes `Steps.noop()`. A disabled feature adds one step that logs
`disabledMessage()` and returns `SKIPPED` (`PatchFactory.java:92`).

## Policies

`core/policy/` has two interfaces and two standard instances (`core/policy/Policies.java`). A feature
never sees them. Only the decorators call them.

| Instance | Used by | Effect |
|---|---|---|
| `FAIL_LOG_ERROR_CONTINUE` | `failSoft` | One ERROR line with the stack trace, then carry on |
| `QUIET_SKIP_INFO` | `requiresTarget` | One INFO line, then skip |

The composition root picks one of each (`CommonProxy.java:48-54`). That is why a missing mod is normal
and a changed shape is loud.

## Outcomes

| Value | Meaning | What a caller sees |
|---|---|---|
| `APPLIED` | The target changed | The patch is in place |
| `SKIPPED` | Nothing done on purpose | Target absent, switch off, or already patched |
| `FAILED` | Could not do the job | The failure was already logged; the boot goes on |

The pipeline's own last-resort `catch (Throwable)` logs at DEBUG only (`FeaturePipeline.java:27`).

## The three lifecycle points

| Hook | What runs | Line |
|---|---|---|
| `preInit` | Read config, snapshot `Toggles`, build context, build both pipelines, log the banner, then run the early pipeline | `CommonProxy.java:43-70` |
| `postInit` | Master switch off: one INFO line and stop. On: run the normal pipeline | `CommonProxy.java:72-78` |
| `serverStarted` | VeinConfig live verify, then `SelfTest.schedule` if asked | `CommonProxy.java:80-94` |

The early gate is narrow on purpose:

```java
if (FMLCommonHandler.instance().getSide() == Side.SERVER && toggles.masterEnabled()) {
    earlyPipeline.run(context);
}
```

`CommonProxy.java:66-69`. Server only, and the master switch must be on. `build` and `buildEarly` are
disjoint: a feature goes to exactly one, by `early()` (`PatchFactory.java:51-64`).

`serverStarted` verifies VeinConfig only when the side is `SERVER`, the master switch is on, and the
feature switch is on. The self-test is scheduled when the master switch and `runSelfTest` are both on,
then each check guards itself.

## Why order is frozen

`FeatureRegistry.register` throws `IllegalStateException("feature registry is frozen")` after
`freeze()` (`FeatureRegistry.java:19-30`). There is one registration point.

Order is the run order, and three things read it:

1. the pipeline sequence;
2. the banner fields;
3. the config key order.

So a new feature lands at the end of the list, and its key appears after the ones already there. A
reorder changes the log and the config layout for every server owner.

## Where to add a step

1. Open the feature class in `features/`.
2. Add a step to `steps()`, in the position you want it to run.
3. Keep the step small: one decision, one effect.
4. Use `ctx.log()`, `ctx.reflect()`, `ctx.toggles()` and `ctx.configDirectory()`. Never a `Config`
   static.

If a later step needs an earlier one, remember that `sequence` stops on `FAILED` and continues on
`SKIPPED`. That asymmetry is deliberate.

## See also
[[Bytecode-Transformers]] · [[Adding-A-Feature]] · [[Config-And-Toggles]]
