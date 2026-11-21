# Building From Source

For a contributor with a clone and no build yet.

Deeper: [docs/dev/SETUP.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/dev/SETUP.md).

## What you need

| Thing | Version | Why |
|---|---|---|
| JDK | 25 | The compiler target. `.java-version` says `25`. |
| JDK | 17 | The GTNH convention plugin resolves a 17 toolchain for helper tasks. |
| Git | any recent | The wrapper and the release engine use tags. |
| Python | 3.8+ | Only for `.github/scripts/release.py` and its tests. No packages. |
| Network | first build only | The GTNH maven, Forge and the pinned dev mods are downloaded. |

Linux and macOS are the supported shells. Windows works through `gradlew.bat`, but the docs assume a POSIX shell.

If Gradle cannot find the 17 toolchain, point `JAVA_HOME_17_X64` at it.

## Clone and first build

```sh
git clone https://github.com/koreaeatsrice/patchee.git
cd patchee
./gradlew build --no-daemon
```

Expect several minutes on the first run. A good run ends with `BUILD SUCCESSFUL` and leaves two jars in `build/libs/`:

- `patchee-<version>.jar` — the release artifact, the one you would ship;
- `patchee-<version>-dev.jar` — the development jar, not a release artifact.

If Gradle reports a missing toolchain, set both JDKs and try again:

```sh
export JAVA_HOME=/opt/jdk-25
export JAVA_HOME_17_X64=/opt/jdk-17
./gradlew build --no-daemon
```

## The four commands that matter

| Command | What it does |
|---|---|
| `./gradlew build --no-daemon` | Compiles, tests, runs Spotless and Checkstyle, and writes `build/libs/patchee-<version>.jar`. |
| `./gradlew test --rerun-tasks` | Forces the tests to run again instead of using the cache. |
| `./gradlew spotlessApply` | Formats the code. Run it before you commit. |
| `./gradlew runServer` | Boots a dev server in `run/server`. Downloads the pinned dev mods on first run. |

`./gradlew runClient` also exists and boots a client in `run/`. `./gradlew spotlessCheck` is what CI checks. `./gradlew --stop` clears the Gradle daemons when one is stuck.

## There is no build.gradle

Do not hunt for a classpath block. The build is `build.gradle.kts`, which is three lines and hands everything to the GTNH convention plugin. The dependencies live in `dependencies.gradle`, the repositories in `repositories.gradle`.

If a task behaves oddly after a dependency change, run `./gradlew --stop` and build again. `org.gradle.configuration-cache` and `org.gradle.parallel` are on, so a stale daemon can hold old state.

## The dev runtime pins

`./gradlew runServer` boots a real dedicated server in `run/server`. Config, logs and worlds land under `run/`, which git ignores.

Two facts about the pins, so you do not chase a phantom bug:

- Twilight Forest is pinned to 2.7.41, the newest build on a resolvable maven. The pin touches the dev runtime only and never reaches a published jar.
- Gendustry and MagicBees are absent: their jitpack artifacts drag in an unresolvable CodeChickenLib pin. Blood Arsenal is absent too, so the smoke boot logs the GlassBreak skip line.

If a dev-server check is skipped with "not installed", that is the pin, not a bug. Check it on a real pack before you call it broken.

## Common first-build failures

| Symptom | Cause | Fix |
|---|---|---|
| `No matching toolchains found` | JDK 17 is missing or hidden | Set `JAVA_HOME_17_X64` and rebuild. |
| `invalid source release` or an odd compiler error | The build ran on the wrong JDK | Set `JAVA_HOME` to JDK 25. |
| Dependency download timeouts | No network, or a proxy blocks the GTNH maven | Build once with network, then work offline. |
| A dev-server check skipped | A pinned mod is absent | Expected. See the pins above. |
| Odd cached behaviour | A stale Gradle daemon | `./gradlew --stop`. |

## First-run checklist

1. `./gradlew build --no-daemon` is green.
2. `./gradlew runServer` reaches `Done` and the log has a `[patchee]` banner.
3. `run/server/config/patchee.cfg` exists, with one `B:enable...` key per feature.
4. With `runSelfTest=true`, the log ends with `[SelfTest] result: N passed, 0 failed`. Some checks may SKIP.
5. `git status` is clean apart from `run/`.

Then go to [[Adding-A-Feature]] or [[Testing]].

## See also
[[Testing]] · [[Adding-A-Feature]]
