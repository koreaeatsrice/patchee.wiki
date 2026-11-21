# Self-test

For an implementer or operator running `runSelfTest`.

Deeper: [docs/internals/SELFTEST.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/internals/SELFTEST.md).

## What it is

An opt-in check that runs inside a live server and writes log lines. It changes nothing in the game. No block, item, recipe or player state is touched.

It is off by default: `runSelfTest` defaults to `false` in `config/patchee.cfg` (`docs/SETTINGS.md:50`).

It exists because a transformed class can load fine and still do the wrong thing. The test runs the patched decision on a real object and compares it with a control that must stay unchanged.

## When it runs

Two switches must both be on: the master switch `enabled` and `runSelfTest`. Only then does `CommonProxy.serverStarted` call `SelfTest.schedule` (`CommonProxy.java:88`).

`SelfTest.schedule(toggles, configDirectory)` registers a one-shot `FirstTick` listener on the FML bus (`SelfTest.java:92-97`). On `TickEvent.Phase.START` the listener unregisters itself and calls `SelfTest.run` (`SelfTest.java:112-121`).

The first tick is deliberate. ServerUtilities builds its claim data while the universe loads, at the same moment `FMLServerStartedEvent` fires. The order of two mods' handlers for one event is arbitrary. Waiting for the first tick means the claim data already exists.

## Output format

`check(what, ok)` logs one line per check (`SelfTest.java:143-152`):

```
[SelfTest] PASS  <what was observed>
[SelfTest] FAIL  <what was observed>
```

The run ends with one summary line:

```
[SelfTest] result: N passed, M failed
```

A missing mod is a `SKIP` line with a reason, never a `FAIL`. A check that cannot set itself up is a `FAIL` with the reason, never a silent pass.

## Expected counts

| Runtime | Checks |
|---|---|
| GTNH pack with VeinMiner | 27 |
| Without VeinMiner | 22 |

Of the 27, seven are Fish Trap checks — three need HarvestCraft, four more need InventoryBogoSorter — and four are ServerUtilities checks. A missing mod turns those into `SKIP`, so a lower total on a thin dev runtime is the pin, not a bug.

Read the summary this way: no `FAIL`, and the total matches what the mods present allow. On the dev runtime Blood Arsenal, Gendustry and MagicBees are absent, so some checks skip there by design.

## The checks

They run one after another in `runChecks` (`SelfTest.java:127-140`).

| Group | What it exercises |
|---|---|
| Dolly | Runs JABBA's own final loop against the live `classExtensions` list. A natural hive and a furnace must stay refused (`SelfTest.java:157-230`). |
| Mattock | Reads the live shovel-material array and checks the shovel material is present once. |
| VeinConfig | Checks the written VeinMiner files, then re-reads them. |
| Aurora break | Runs the break-speed decision on a synthetic player and block. |
| Arctic fur break | The same decision for the fur set. |
| TeamChunkCap | Builds a one-member team and a multi-member team, compares the raw sums with the patched answers, and sweeps real claims until the server refuses (`SelfTest.java:533-712`). |
| FinalCastleBreak | Checks the registered block set and the break floor. |
| Fertilizer | Checks the enriched fertilizer recipe is registered exactly once. |
| Fish Trap | Checks the move hotkeys are registered. |
| GlassBreak | Checks the armour threshold from both sides of the boundary. |

## Running it on dev

```sh
# run/server/config/patchee.cfg
#   B:runSelfTest=true
./gradlew runServer
```

Then read the run log for the `[SelfTest]` lines.

## Running it on a real server

1. Set `B:runSelfTest=true` in `config/patchee.cfg`.
2. Restart the server.
3. Read `logs/latest.log` and find `[SelfTest] result:`.
4. Set the key back to `false`.

Patchee documents no restart command, so use the one your server already uses. A "reload" does not re-read the config and does not run the test.

Run it once after an install or a pack update. Leaving it on costs one tick per boot and adds log lines.

## What CI does with it

The smoke job sets `runSelfTest=true` in a throwaway server, waits for the result line, and fails when the line is missing or when any `[SelfTest] FAIL` appears (`docs/internals/SELFTEST.md:82`). See [[CI-And-Workflows]].

So a feature that arms but fails its own check still fails CI.

## What a PASS does not mean

- It does not mean a transformer matched. The transformer's `patched ... <n> site(s)` line is the proof of that.
- It does not mean a client sees anything. The test runs on a dedicated server, and client-only features log their skip there.
- It does not mean a stock client can join. That is a manual check.

Three things together prove a transformer-backed feature: the transformer's site-count line, the feature's `armed` line, and the self-test on real objects.

## Adding a check

1. Write a `private void checkYourFeature()` in `SelfTest`, following an existing one.
2. Exercise the real decision, not the class name.
3. Include a control that must stay unchanged.
4. Call `check("what was observed", condition)`. Do not log PASS yourself.
5. Add the call to `runChecks`.
6. If the check needs a mod that may be absent, log a `SKIP` with the reason and return.

## See also
[[Testing]] · [[CI-And-Workflows]]
