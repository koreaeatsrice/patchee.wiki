# Adding A Feature

A feature is one class plus one line in the registry. Pick the shape first, because it decides the cost and the review.

| Shape | When it fits | Cost |
|---|---|---|
| Plain feature | A field write, a registry change, a config write or an event listener. | Lowest, and the default. |
| Transformer-backed | A constant, a return value or a constructor argument inside another mod's compiled method, with no hook and no config key. | Highest: bytecode, shape checks, matcher tools. |
| Client shape | Cosmetic and inert without Patchee, like NEI's F7 overlay. | Low, but it needs a written reason and a side guard. |

Then pick a side: server-only, both-sides-optional, or client-only. Write both choices in the pull request. [[Client-And-Server-Sides]] has the decision table.

## Check the target first

Run `javap` on the jar the pack ships and confirm the field, method or constant before you design around it. If the field is `final`, a reflection write may fail or be rejected by the JVM, so find that out early.

## The recipe

1. Write `features/YourFeature.java`, implementing `core.Feature`. Fill in `id()`, `configKey()`, `defaultEnabled()`, `description()`, `disabledMessage()`, `failureMessage()`, `targetClass()`, `missingTargetMessage()` and `steps()`. `id()` doubles as the log prefix and banner field, so it does not change once shipped.
2. Do the work in a step. Read settings from `ctx.toggles()` and files from `ctx.configDirectory()`. There is no `try/catch` around the work: the step throws and `failSoft` reports it through the failure policy.
3. Register it with one line in `features/PatcheeFeatures.standard()`, where it should run. Order is run order, banner order and config key order.
4. Add a setting only if you need a value rather than a switch. A value needs a field in `core/Toggles` and `Config.Snapshot`, a read in `Config.synchronizeConfiguration`, a default in `Config`, and an accessor. The switch comes from the registry and needs nothing.
5. Add a self-test check: run the patched decision on a real object, run a control that must stay unchanged, and report with `check(...)`. If the check cannot run on a dedicated server, log a SKIP with the reason.
6. Add tests, at minimum a JUnit test for the pure decision. If you touch a real mod's field names, add a real-jar test gated on an environment variable.
7. Update the docs in the same pull request: a row in `docs/FEATURES.md`, a row per key in `docs/SETTINGS.md`, and one `README.md` bullet.

The transformer variant adds `asm/YourTransformer.java` with its name gate and `catch (Throwable)`, one line in `FMLPlugin.getASMTransformerClass()`, `features/YourPatch.java` for the byte editing, and `features/YourSettings.java` if the patch needs a value before Forge config exists.

## The README bullet

One sentence, at most 18 words after the dash. `ReadmeFeatureSentencesTest` enforces it and the build fails if you go over.

## Things that get sent back

- Do not edit `Config.java` by hand for a plain feature. The key, the banner field and the wiring come from the registry.
- Do not rename a config key or change a default quietly. Both are user-facing.
- Do not change a documented INFO or ERROR line without saying so. Operators and CI grep those lines.
- Do not add a packet, a network channel or an `IMessage` class.
- Do not make the jar required on the client.
- Do not copy another mod's source, art or sound. See [[Licences-And-Clean-Room]].
- Do not throw out of a transformer. It catches `Throwable`, logs ERROR and returns the original bytes.
- Do not guess a name. Check it with `javap`.

## Done means

The target was confirmed with `javap`. The class implements `core.Feature` and is registered in run order. There is no raw `try/catch` around the work and no `Config` static read inside a step. A self-test check exists with a control that stays unchanged, and a JUnit test covers the decision. The doc rows are updated and the bullet fits the limit. `./gradlew spotlessApply` and `./gradlew build --no-daemon` are green, the no-packet grep prints nothing, and a stock client still joins.

If a box cannot be ticked, say which one and why in the pull request. That is worth more than a check you ran without looking at the output.
