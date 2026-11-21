# Adding a feature

For a contributor adding behaviour. The full worked page is
[ADDING-A-FEATURE.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/dev/ADDING-A-FEATURE.md); this is the
checklist.

## Pick the shape

- **Plain feature** — a field write, registry change, config write or event listener. Default.
- **Transformer-backed** — the change is a constant, a return value or a constructor argument inside another mod's
  compiled method, with no hook. Rare.
- **Client shape** — SERVER-ONLY, BOTH-SIDES-OPTIONAL, or CLIENT-ONLY (cosmetic and inert only).

## A plain feature

1. Add `features/YourFeature.java` implementing `core.Feature`.
2. Return a stable `id()`, a stable `configKey()`, a default, and a plain `description()`.
3. Return `targetClass()` (or `null`), the two messages, and `steps()`.
4. Use `Steps.sequence`, `Steps.withStaticField`, `Steps.present`, `Steps.note`.
5. Read settings through `ctx.toggles()`, files through `ctx.configDirectory()`. Never `Config` statics.
6. Add one `registry.register(new YourFeature())` line to `PatcheeFeatures.standard()`.
7. Do not edit `Config.java`: the key, comment and banner field come from the registry.

The steps run under a fail-soft decorator. Let a step throw and be reported; do not swallow an exception around
its main work.

## Settings

An on/off switch is automatic. A value needs: a field in `Toggles`, a field and read in `Config`, an accessor, a
row in `docs/SETTINGS.md`, and a `*Settings` early reader if a transformer needs it. Never rename a key.

## Prove it

- a `SelfTest` check with a control that must stay unchanged;
- a unit test for any pure decision;
- a real-jar test when a field name is the risk;
- a matcher run for a transformer;
- the client check: does a stock client still join?

## Document it

In the same PR:

- a row in `docs/FEATURES.md`;
- a row in `docs/SETTINGS.md`;
- one README bullet if a player sees it (one sentence, at most 18 words after the dash);
- a client note in `docs/guide/CLIENT.md` if it has a client half.

## Transformer variant

Add `asm/YourTransformer.java`, one line in `FMLPlugin.getASMTransformerClass()`, `features/YourPatch.java`, and a
`Feature` for the switch, banner and self-test. The transformer must name-gate, catch `Throwable`, log a site count,
be idempotent, and return the original bytes on any doubt.

## Definition of done

- [ ] the code, registered in `PatcheeFeatures.standard()`;
- [ ] the config key and, if needed, the `Toggles` field;
- [ ] a `SelfTest` check, or a written reason why it cannot be checked;
- [ ] a unit test for the pure decision;
- [ ] a real-jar or matcher check when bytecode is involved;
- [ ] rows in `docs/FEATURES.md` and `docs/SETTINGS.md`;
- [ ] a README bullet if a player sees it;
- [ ] the client check answered in the PR;
- [ ] a green `./gradlew build --no-daemon`.

## See also

- [Bytecode transformers](Bytecode-Transformers) — the patch contract.
- [Testing](Testing) — the layers.
- [How the pipeline works](How-The-Pipeline-Works) — the decorators.
