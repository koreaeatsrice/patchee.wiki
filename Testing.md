# Testing

Use the cheapest layer that can fail for the reason you changed. A docs change needs none of them, and a new transformer needs the whole set.

| Layer | Where it runs | What it proves |
|---|---|---|
| JUnit 5 in `src/test/java` | `./gradlew test`, no game | The pure decisions: thresholds, team-limit maths, config parsing, byte matching on synthetic classes. |
| Real-jar tests | `./gradlew test` with an environment variable | Field names and descriptors against a real mod jar. |
| Matcher tools in `tools/matcher-check/` | A shell, by hand | A transformer against the jar the pack ships. |
| Smoke job in `ci.yml` | GitHub Actions, a dev server | The server boots, each feature arms, the self-test passes. |

## Unit tests

Plain JUnit 5, no Minecraft bootstrap. When a class needs a `World` before it can be tested, pull the decision into a static helper, the way `TeamChunkCap` and `BreakHardness` do.

One behaviour per test, named for the behaviour: `glassBreakDoesNotCutWhenFourPiecesWorn`, not `testGlass1`. Include the negative case too, such as a value below the threshold or a config with the key missing. Do not loosen an assertion to get a green build. `ReadmeFeatureSentencesTest` guards the README bullets at one sentence and 18 words.

## Transformer tests

Each patch test builds synthetic bytes with ASM and asserts four things: the site count and instruction sequence, that a second pass returns the input unchanged, that a non-target class comes back byte-identical, and that a right-name wrong-shape class returns the original bytes with a failure state instead of throwing.

`FinalCastleBreakPatchTest` builds its cases from Twilight Forest bytes committed under `src/test/resources/finalcastlebreak/`. `HandshakeModListPatchTest` reads FML's own class from the build classpath instead, and fails rather than skips when the class is missing. That is deliberate: a skip-based green build would turn a broken patch into a passing suite.

## Real-jar tests and matcher tools

Third-party jars cannot be redistributed, so those tests read a jar you point at and skip when the variable is unset:

```sh
PATCHEE_GREGTECH_JAR=/path/to/gregtech.jar ./gradlew test --rerun-tasks
```

`PollutionVisualsRealJarTest` checks every GregTech field name and descriptor the visual guard writes. `SuperTankRealJarTest` checks that `ItemMachines.onUpdate` calls `addPotionEffect` four times and carries the 64000 mB carry rule and the four debuff durations. `PATCHEE_IC2_JAR` and `PATCHEE_GRAVISUITE_JAR` do the same for the flight patches. Forge's own classes are part of the build, so tests of those never skip.

`tools/matcher-check/` runs the real transformer over the real jar and prints a count: `MatcherCheck` for ServerUtilities expects `RESULT: 8/8 PASS`, `CastleCheck` for Twilight Forest expects `10/10 PASS`, and `ChestplateCheck` for IC2 expects `18/18 PASS`. Run the tool before and after a patch change.

A matcher that never fires is silent. Every layer asserts a number instead of "no exception". A production jar carries SRG member names and the dev dependency carries MCP names, and the tools check both, because the instruction shape is what a patch matches.

## Testing a transformer in order

Synthetic bytes first, then the real jar, then a dev server so the JVM verifier sees the patched class in a real load, then a second pass for idempotence, then a right-name wrong-shape class to confirm it logs ERROR and hands back the original bytes. Never test a transformer by dropping an unreviewed jar on a live server.

## Claims that are not evidence

"It compiles" is not a test result. "The class loaded" does not prove the patch applied; `TeamChunkCapFeature` checks its own `patchApplied()` flag for that reason. "Works on my client" does not prove the stock-client contract, which needs a client without the jar. A green local build does not prove the smoke job, which runs a different pack.
