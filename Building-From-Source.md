# Building From Source

You need two JDKs. The compiler target is JDK 25, which is also what `.java-version` names. The GTNH convention plugin resolves a JDK 17 toolchain for a few helper tasks, such as the interface injection step, and it will try to download one if it cannot find it. Exporting `JAVA_HOME_17_X64` saves that download; CI exports it for the same reason.

Git is needed for the wrapper and for the release engine's tags. Python 3.8 or newer is needed only for `.github/scripts/release.py` and its tests, and it uses no packages. The first build downloads the GTNH maven, Forge and the pinned dev mods, so it needs a network connection.

```sh
git clone https://github.com/koreaeatsrice/patchee.git
cd patchee
./gradlew build --no-daemon
```

The first run takes several minutes. A good one ends with `BUILD SUCCESSFUL` and leaves two jars in `build/libs/`: `patchee-<version>.jar`, which is the one you would ship, and `patchee-<version>-dev.jar`, which is a development jar and not a release artifact.

If Gradle cannot find a toolchain, set both explicitly and try again:

```sh
export JAVA_HOME=/path/to/jdk-25
export JAVA_HOME_17_X64=/path/to/jdk-17
./gradlew build --no-daemon
```

## The commands you actually use

| Command | What it does |
|---|---|
| `./gradlew build --no-daemon` | Compiles, tests, runs Spotless and Checkstyle, writes the jars. |
| `./gradlew test --rerun-tasks` | Runs the tests again instead of taking them from the cache. |
| `./gradlew spotlessApply` | Formats the code. Run it before you commit. |
| `./gradlew runServer` | Boots a dedicated dev server in `run/server`. |

`./gradlew runClient` boots a client in `run/`. `./gradlew spotlessCheck` is the check CI runs, and `./gradlew --stop` clears a stuck daemon.

## There is no build.gradle

The build file is `build.gradle.kts`, three lines that hand everything to the GTNH convention plugin. Dependencies are in `dependencies.gradle` and repositories in `repositories.gradle`. Do not look for a classpath block to edit.

Configuration cache and parallel builds are both on. If a task behaves oddly after a dependency change, `./gradlew --stop` and build again; a daemon can hold old state.

## The dev runtime is not the pack

`runServer` is a real dedicated server with its own config and world under `run/`, which git ignores. Two pins are worth knowing before you chase a bug that is not there:

Twilight Forest is pinned to 2.7.41, the newest build on a maven that resolves. The pack's newer build is not published there. The pin never reaches a release jar.

Gendustry and MagicBees are absent, because their jitpack artifacts drag in a CodeChickenLib pin that will not resolve. Blood Arsenal is absent too, so the smoke boot logs the GlassBreak skip line. A check that skips with "not installed" on the dev runtime is the pin, not a broken fix; confirm it on a real pack.

## Before you write code

Run the build once and boot the server once. Then check five things: the build is green, `runServer` reaches `Done` and logs a `[patchee]` banner, `run/server/config/patchee.cfg` exists with one `B:enable...` key per feature, the self-test reports `0 failed`, and `git status` is clean apart from `run/`.

From there, [[Adding-A-Feature]] has the recipe and [[Testing]] has the four layers that prove a change.
