# Building from source

For a contributor with a clone and no build yet. The detailed setup page is
[SETUP.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/dev/SETUP.md).

## Requirements

| Thing | Version |
|---|---|
| JDK | 25 (`.java-version`) |
| JDK | 17 (a toolchain for helper tasks) |
| Git | recent |
| Python | 3.8+ for the release engine tests |

The first build downloads the GTNH maven, Forge and the dev-runtime mods. Later builds are incremental.

## Build

```sh
git clone https://github.com/koreaeatsrice/patchee.git
cd patchee
./gradlew build --no-daemon
```

A green run ends with `BUILD SUCCESSFUL` and writes:

- `build/libs/patchee-<version>.jar` — the jar you ship;
- `build/libs/patchee-<version>-dev.jar` — for a dev run, not a release.

If Gradle cannot find a toolchain:

```sh
export JAVA_HOME=/path/to/jdk-25
export JAVA_HOME_17_X64=/path/to/jdk-17
./gradlew build --no-daemon
```

## Everyday commands

| Command | Does |
|---|---|
| `./gradlew build --no-daemon` | Compile, test, Spotless, Checkstyle, jar. |
| `./gradlew test --rerun-tasks` | Force the tests. |
| `./gradlew spotlessApply` | Format. |
| `./gradlew runServer` | Dev server in `run/server`. |
| `./gradlew runClient` | Dev client in `run/`. |
| `python3 .github/scripts/test_release.py` | Release engine tests. |

## Dev-runtime pins

- Twilight Forest 2.7.41: the newest build on a resolvable maven. It affects `runServer` only.
- Gendustry and MagicBees are absent: their jitpack artifacts need an unresolvable CodeChickenLib pin.
- Blood Arsenal is absent, so the GlassBreak feature logs its skip line locally.

A feature that skips locally with "not installed" is the pin, not a bug. Check it on a real pack.

## IDE

Import the Gradle project and set both the project SDK and the Gradle JVM to JDK 25. Do not commit `.idea/`,
`.vscode/`, `*.iml` or a run configuration.

## See also

- [Adding a feature](Adding-A-Feature) — the recipe.
- [Testing](Testing) — the four layers.
- [Develop workflow](https://github.com/koreaeatsrice/patchee/blob/main/docs/dev/WORKFLOW.md) — branch and PR.
