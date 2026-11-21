# Testing

For a contributor who has to prove a change works.

Deeper: [docs/dev/TESTING.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/dev/TESTING.md).

Tests run in four layers. Each layer can prove a different thing. Pick the cheapest layer that can fail
for the reason you changed.

| Layer | Where it runs | What it proves |
|---|---|---|
| JUnit 5 | `./gradlew test`; no game | Plain decisions: thresholds, team-limit maths, config parsing, byte matching on fake classes. |
| Real-jar gate | `./gradlew test` with an env var | Field names and descriptors against a real GregTech jar. Third-party jars are skipped unless the var is set; Forge's own classes are always present and that test never skips. |
| Matcher tools | A shell, by hand | A transformer against the real jar bytes: site count, opcode order, idempotence, pass-through. |
| CI smoke job | GitHub Actions, real dev server | The server boots, each feature arms, the self-test passes. |

A docs-only change needs none of them. A new transformer needs all four.

## Run all tests

```sh
./gradlew test --rerun-tasks
```

`--rerun-tasks` forces the tests to run. Gradle caches a green result, so without it you may see nothing.

## Run one test class

```sh
./gradlew test --tests "com.jointspaceforce.patchee.features.LightOverlayPatchTest"
./gradlew test --tests "com.jointspaceforce.patchee.features.TeamChunkCapPatchTest"
```

A test name says the behaviour, not the method. For example `runningItTwiceChangesNothing`.

If a class needs a `World` to be built, move the decision into a static helper and test the helper.
`TeamChunkCap` and `BreakHardness` do this.

Always add the negative case: a value under the threshold, a class of the wrong shape, a config with the
key missing. Do not loosen an assertion to make a build pass.

## What a patch test asserts

Each patch has a test that builds fake bytes with ASM. The test checks:

- the site count and the resulting instruction order;
- idempotence: a second pass returns the same bytes;
- a non-target class comes back byte-identical;
- a right-name, wrong-shape class returns the original bytes and a failure state, not an exception.

The five tests are `LightOverlayPatchTest`, `TeamChunkCapPatchTest`, `FinalCastleBreakPatchTest`,
`ChestplateFlightPatchTest` and `GraviSuiteFlightPatchTest`.

## Matcher tools

`tools/matcher-check/` runs the real transformer over the real jar. Run it by hand from a shell. Each
tool prints a result line you can compare:

| Tool | Target | Expected |
|---|---|---|
| `MatcherCheck.java` | ServerUtilities `ServerUtilitiesTeamData` | `RESULT: 8/8 PASS` |
| `CastleCheck.java` | Twilight Forest castle and thorns | `RESULT: 10/10 PASS` |
| `ChestplateCheck.java` | IC2 `ItemArmorQuantumSuit` | `RESULT: 18/18 PASS` |

The README in that folder has the exact `javac` and `java` classpath. A production jar carries SRG
names and a dev jar carries MCP names. The tools check the instruction shape, not the member name.

A matcher that never fires is silent. That is why the tool asserts a count, not "no exception".

## Real-jar gate

`PollutionVisualsRealJarTest` reads GregTech class files and checks every field name the visual guard
writes. It runs only when the env var is set:

```sh
PATCHEE_GREGTECH_JAR=/path/to/gregtech.jar ./gradlew test --rerun-tasks
```

When the var is unset, JUnit skips the test. So a normal build needs no third-party jar. Run this gate
when you add or change a reflection target whose field names could drift. Do not commit the jar.

## A skip is not a pass

A missing mod is a SKIP. A SKIP is not a failure, and it is not proof either. A FAIL is a failure even
when the server still boots.

A skip is only allowed for a third-party jar we may not redistribute. When the subject is part of the
build, a missing class must fail the test, not skip it. `HandshakeModListPatchTest` is that pattern: it
reads the real Forge class and fails with a message when it is absent. Skip-based green builds are banned
for that path.

The smoke job greps for the result line and for any `[SelfTest] FAIL`. A missing result line fails the
job.

## What a green test does not prove

A PASS means the patched decision gave the right answer on a real object, with a control that did not
change. It does not mean:

- that a transformer matched; the transformer's site-count line is the proof of that;
- that a client will see anything; the test runs on a dedicated server and client features log a skip;
- that a stock client can join; `HandshakeModListPatchTest` proves the hook on the real Forge class, and the two-machine run is still a manual check.

"It compiles" is not a test result. "The class loaded" does not prove the patch applied. "Works on my
client" does not prove the stock-client contract. A green local build does not prove the smoke job,
because the smoke job runs a different pack.

## See also
[[Building-From-Source]] · [[Self-Test]] · [[Bytecode-Transformers]]
