# Testing

For a contributor who needs to prove a change. The full page is
[TESTING.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/dev/TESTING.md).

## Four layers

| Layer | Command | Proves |
|---|---|---|
| JUnit 5 | `./gradlew test --rerun-tasks` | Pure decisions and byte matching on synthetic classes. |
| Real-jar | `PATCHEE_GREGTECH_JAR=... ./gradlew test` | Field names and descriptors against a real jar. |
| Matcher tools | `tools/matcher-check/` by hand | A transformer against real bytes: sites, sequence, idempotence, failure. |
| Smoke job | `ci.yml` | The server boots, features arm, the self-test passes. |

## Expected matcher results

| Tool | Target | Result |
|---|---|---|
| `MatcherCheck` | ServerUtilities team data | `8/8 PASS` |
| `CastleCheck` | Twilight Forest castle blocks | `10/10 PASS` |
| `ChestplateCheck` | IC2 quantum suit | `18/18 PASS` |

A matcher that never fires is silent, which is why the tools assert a count instead of "no exception".

## Transformer tests

Each patch test asserts:

- the site count and instruction sequence;
- idempotence: a second pass returns the input;
- a non-target class comes back byte-identical;
- a right-name, wrong-shape class returns the original bytes and a failure state.

Then run the matcher against the real jar, then `./gradlew runServer` so the JVM verifier sees the patched class.

## Self-test

```ini
B:runSelfTest=true
```

Restart and look for `[SelfTest] result: N passed, 0 failed`. The count depends on installed mods. A `SKIP` is a
missing mod; a `FAIL` is a real regression.

## What not to claim

- "It compiles" is not a result.
- "The class loaded" does not prove the patch applied; check the site-count line.
- "Works on my client" does not prove the stock-client contract.

## Commands

```sh
./gradlew test --rerun-tasks
PATCHEE_GREGTECH_JAR=/path/to/gregtech.jar ./gradlew test --rerun-tasks
cd tools/matcher-check && javac ... && java ...
```

The exact matcher classpath is in `tools/matcher-check/README.md`. Read its live-versus-dev note before comparing
bytecode by eye.

## See also

- [Self-Test](Self-Test) — what the checks do.
- [Bytecode transformers](Bytecode-Transformers) — the contract.
- [CI and workflows](CI-And-Workflows) — what runs on a PR.
