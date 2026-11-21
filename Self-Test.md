# Self-test

For an implementer or operator using `runSelfTest=true`. The detailed page is
[SELFTEST.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/internals/SELFTEST.md).

## When it runs

`SelfTest.schedule` registers a one-shot `FirstTick` listener. On the first server tick it unregisters itself and
runs. The first tick is used because ServerUtilities builds its claim data while the universe loads, at the same
moment the server-started event fires, and handler order is arbitrary.

It is opt-in: `B:runSelfTest=false` by default. It runs only when the master switch and this key are both on.

## Output

```
[SelfTest] PASS  ...
[SelfTest] FAIL  ...
[SelfTest] result: 27 passed, 0 failed
```

The total depends on installed mods: 27 on the GTNH pack with VeinMiner, 22 without. A missing mod is a `SKIP`,
never a `FAIL`.

## What it checks

One check per feature area: Dolly gate, mattock, VeinConfig, Aurora break, arctic fur, TeamChunkCap,
FinalCastleBreak, enriched fertilizer, Fish Trap, GlassBreak. The checks run the patched decision on real objects
and include a control that must stay unchanged. The TeamChunkCap check compares raw member sums with the patched
answer and sweeps real claims until the server refuses.

## What a PASS means

It means the patched decision produced the expected result on a real object. It does **not** mean a transformer
matched, a client will see anything, or a stock client can join.

For a transformer-backed feature, three layers are needed:

1. the transformer's site-count line;
2. the feature's armed line, gated on `patchApplied`;
3. the self-test.

## Running it

Set the key, restart, read `logs/latest.log`, set it back to `false`. CI sets it automatically and fails on a
missing result line or any `FAIL`.

## Adding a check

1. Write `private void checkYourFeature()` in `SelfTest`.
2. Exercise the real decision, not the class name.
3. Include a control that must stay unchanged.
4. Report with `check("what was observed", condition)`; do not log PASS yourself.
5. Add the call to `runChecks`.
6. If the mod may be absent, log a `SKIP` with the reason and return.

## See also

- [Testing](Testing) — the other layers.
- [CI and workflows](CI-And-Workflows) — the smoke job.
- [Feature list](Feature-List) — what each check covers.
