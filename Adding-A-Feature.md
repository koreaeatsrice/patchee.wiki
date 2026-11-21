# Adding A Feature

For a contributor adding behaviour to Patchee.

Deeper: [docs/dev/ADDING-A-FEATURE.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/dev/ADDING-A-FEATURE.md).

The worked example there is `DollyFix`, start to finish. Read it before you write code. This page is the shape of the job.

## Step 0: pick the shape

Ask what you are changing. The answer picks the shape.

| Shape | Use it when | Cost |
|---|---|---|
| Plain feature | The change is a field write, a registry change, a config write or an event listener. | Lowest. This is the default. |
| Transformer-backed | You must change a constant, a return value or a constructor argument inside another mod's compiled method, with no hook. | Highest. Bytecode, shape checks, matcher tools. |
| Client shape | The change is cosmetic and inert without Patchee, like NEI's F7 overlay. | Lowest, but it needs a written reason. |

Any shape also picks a side: server-only, both-sides-optional, or client-only. Server-only is preferred. Write the choice in the PR body.

## The recipe

1. Look at the real target. Run `javap` on the jar the pack ships and confirm the field, method or constant. Never guess a name.
2. Write `features/YourFeature.java`, implementing `core.Feature`. Fill in `id()`, `configKey()`, `defaultEnabled()`, `description()`, `disabledMessage()`, `failureMessage()`, `targetClass()`, `missingTargetMessage()` and `steps()`.
3. Do the work in the step. Read settings from `ctx.toggles()` and files from `ctx.configDirectory()`. No raw `try/catch` around the work: the step throws and `failSoft` reports it.
4. Register it with one line in `features/PatcheeFeatures.standard()`, in run order.
5. Add settings only if you need a value, not a switch. A value needs a field in `core/Toggles` and `Config.Snapshot`, a read in `Config.synchronizeConfiguration`, a static default in `Config`, and an accessor.
6. Add a self-test check. Run the patched decision on a real object, run a control that must stay unchanged, and report with `check(...)`. If the check cannot run on a dedicated server, log a SKIP with the reason.
7. Add tests. At minimum a JUnit test for the pure decision. If you touch a real mod's field names, add a real-jar test gated on an environment variable.
8. Update the docs in the same PR: a row in `docs/FEATURES.md`, a row per key in `docs/SETTINGS.md`, and one `README.md` bullet.
9. Check the client half, then build. `./gradlew spotlessApply` then `./gradlew build --no-daemon` then `./gradlew test --rerun-tasks`.

The transformer variant adds four things: `asm/YourTransformer.java` with the name gate and a `try/catch Throwable`, one line in `FMLPlugin.getASMTransformerClass()`, `features/YourPatch.java` for the byte editing, and `features/YourSettings.java` if the transformer needs a value before Forge config exists.

## The README bullet

The bullet is one sentence of at most 18 words after the dash. `ReadmeFeatureSentencesTest` enforces that, and the build fails if you go over. Count the words before you push.

## What you must not do

- Do not edit `Config.java` by hand for a plain feature. The config key, the banner field and the pipeline wiring all come from the registry.
- Do not rename a config key. Names, defaults and comments in `config/patchee.cfg` are user-facing. Add a key; never rename one.
- Do not change a documented INFO or ERROR line silently. Operators and CI grep those lines. If the PR is about that line, say so.
- Do not add a packet, a network channel or a `IMessage` class. The no-packet grep must print nothing.
- Do not make the jar required on the client. A PR that does is rejected by policy.
- Do not copy another mod's source, art or sound. Clean room only. A patch may rewrite bytecode; it may not vendor the original.
- Do not throw out of a transformer. It must catch `Throwable`, log ERROR and return the original bytes.
- Do not guess a class, field or method name. Verify it with `javap`.

## Definition of done

- [ ] The target was confirmed with `javap`, not from memory.
- [ ] The feature class implements `core.Feature` and is registered in run order.
- [ ] No raw `try/catch` around the work. No `Config` static reads inside a step.
- [ ] A self-test check exists, with a control that must stay unchanged.
- [ ] A JUnit test covers the pure decision.
- [ ] `docs/FEATURES.md`, `docs/SETTINGS.md` and the `README.md` bullet are updated.
- [ ] The `README.md` bullet is one sentence of at most 18 words.
- [ ] A stock client still joins with no error.
- [ ] The no-packet grep prints nothing.
- [ ] `./gradlew spotlessApply` and `./gradlew build --no-daemon` are green.
- [ ] The PR body has the three required sections.
- [ ] Two hostile reviews approve the final commit.

If a box cannot be ticked, say why in the PR. An honest SKIP beats a fake PASS.

## See also
[[Testing]] · [[Review-And-Merge]]
