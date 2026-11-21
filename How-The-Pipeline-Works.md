# How the pipeline works

For an implementer reading `core/`. The detailed page is
[PIPELINE.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/internals/PIPELINE.md).

## The shape

```
FeatureRegistry -> PatchFactory -> FeaturePipeline
```

A `Feature` is a descriptor plus a list of `Step`s. The factory wraps each step in decorators. The pipeline runs
them once, in registration order.

## Feature

| Method | Used for |
|---|---|
| `id()` | Log prefix and banner field. |
| `configKey()` | The config key. |
| `defaultEnabled()` | Value when the key is absent. |
| `description()` | The config comment. |
| `disabledMessage()` / `failureMessage()` | The two log lines. |
| `targetClass()` / `missingTargetMessage()` | The presence gate. |
| `steps()` | The work. |
| `early()` | `true` only for VeinConfig, which must run before VeinMiner's `preInit`. |

## Outcome

- `APPLIED` — the target changed.
- `SKIPPED` — nothing to do on purpose.
- `FAILED` — it could not do the job, and the failure was reported.

## Decorators

`PatchFactory` builds, innermost first:

```
Steps.sequence(steps) -> failSoft -> requiresTarget -> logged
```

- `failSoft` catches `Throwable`, reports through the failure policy, returns `FAILED`.
- `requiresTarget` is outside fail-soft, so an absent class is a quiet skip.
- `logged` logs at DEBUG only.

A disabled feature contributes one step that logs and skips.

## Early versus normal

`buildEarly` and `build` are disjoint. A feature is in one, by `early()`. The early pipeline runs at Patchee's
`preInit` on a dedicated server. The normal one runs at `postInit`.

## Registry

`FeatureRegistry` is an ordered list with a freeze. The only registration point is
`features/PatcheeFeatures.standard()`, which registers 17 features and freezes. Order is run order.

## Context

A step gets everything from `PatchContext`: logger, `Toggles` snapshot, failure policy, missing-target policy,
`Reflective`, and `config/`. No global state.

## Reflection

`Reflective` turns `ClassNotFoundException` and `LinkageError` into `null`, so a missing mod is a skip. It also has
the idempotent helpers `appendIfAbsent` and `extendMaterials`.

## See also

- [Bytecode transformers](Bytecode-Transformers) — the other half.
- [Self-Test](Self-Test) — how a feature proves itself.
- [Adding a feature](Adding-A-Feature) — the recipe.
