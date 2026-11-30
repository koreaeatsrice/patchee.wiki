# Self-Test

A transformed class can load and still do the wrong thing. `runSelfTest` is the check you can switch on in a live server to catch that. It writes log lines and changes nothing in the game: no block, item, recipe or player state is touched. It's off by default because most boots don't need it.

The test runs the patched decision on a real object and compares it with a control that must stay unchanged.

## When it runs

Two switches have to be on: `enabled` and `runSelfTest`. Then `CommonProxy.serverStarted` calls `SelfTest.schedule`, which registers a one-shot `FirstTick` listener on the FML bus. On the first `TickEvent.Phase.START` the listener unregisters itself and runs the checks.

The first tick is deliberate. ServerUtilities builds its claim data while the universe loads, at the same moment `FMLServerStartedEvent` fires, and the order of two mods' handlers for one event is arbitrary. Waiting means the data exists.

## The output

`check(what, ok)` writes one line per check and counts it:

```
[SelfTest] PASS  <what was observed>
[SelfTest] FAIL  <what was observed>
```

The run ends with `[SelfTest] result: N passed, M failed`. The total depends on which mods are installed, so compare it with what your pack carries rather than with a number from another server. A missing mod gives a `SKIP` with the reason. A check that cannot set itself up gives a `FAIL`, also with the reason.

## The checks

| Group | What it exercises |
|---|---|
| Dolly | JABBA's own final loop against the live `classExtensions` list. A natural hive and a furnace must stay refused. |
| Mattock | The live shovel-material array, with the shovel material present once. |
| SuperTankFix | The clear decision with plain booleans: a Patchee client and a local client clear; a stock client, an empty carry and a player with no effects are left alone. |
| VeinConfig | The written VeinMiner files, then a re-read. |
| Aurora and arctic fur | The break-speed decision on a synthetic player and block. |
| TeamChunkCap | A one-member and a multi-member team, the raw sums against the patched answers, then real claims until the server refuses. |
| FinalCastleBreak | The registered block set and the break floor. |
| Enriched fertilizer | The recipe is registered exactly once. |
| Fish Trap | The move hotkeys are registered. |
| GT++ fish trap | The shift-click hook is in the loaded class, the inventory is 15 slots, and the slot type refuses input. |
| GlassBreak | The armour threshold from both sides of the boundary. |

A check that skips on the dev runtime is usually the pin: Blood Arsenal, Gendustry and MagicBees are not there. Confirm on a real pack before calling it a bug.

## Running it

On a real server, set `B:runSelfTest=true`, restart, read `logs/latest.log`, then set the key back to `false`. Run it once after an install or a pack update. Leaving it on costs one tick per boot plus the lines.

On the dev runtime, put the same line in `run/server/config/patchee.cfg` and run `./gradlew runServer`. The smoke job in CI does exactly this and fails if the result line is missing or any `[SelfTest] FAIL` appears, so a feature that arms and then fails its own check still fails the build.

## Limits of a PASS

A PASS does not prove the transformer matched; the transformer's site-count line does that. It says nothing about what a client sees, because the test runs on a dedicated server. A stock client joining is a manual check. What a transformer-backed feature needs is the site count, the feature's `armed` line, and the self-test on real objects.

## Adding a check

Write `private void checkYourFeature()`, exercise the real decision rather than the class name, include a control that must stay unchanged, and report with `check("what was observed", condition)`. Add the call to `runChecks`, and log a SKIP with the reason if the check needs a mod that may be absent.
