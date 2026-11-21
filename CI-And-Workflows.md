# CI and workflows

For a maintainer reading a red check.

Deeper: [docs/ops/CI.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/ops/CI.md).

## The four workflows

| File | Trigger | Purpose |
|---|---|---|
| `ci.yml` | Push to `main`, PR to `main` | Build, smoke test, release-engine tests. |
| `release.yml` | `workflow_dispatch`, push of a `v*` tag | Prepare notes, build the tag, open a draft release. |
| `security.yml` | Push/PR to `main`, weekly cron `0 6 * * 1` | Submit the Gradle dependency graph for Dependabot alerts. |
| `dependabot-automerge.yml` | PR event | Enable squash auto-merge for a genuine Dependabot PR. |

## The three jobs in `ci.yml`

| Job | What it does | What it gates |
|---|---|---|
| `Build & Format` | Validates the wrapper, sets up JDK 17 and JDK 25, runs `./gradlew build --no-daemon`, uploads `build/libs/*.jar` excluding `-dev` and `-sources`. | Compile, unit tests, Spotless, Checkstyle. |
| `Server smoke test (self-test must pass)` | Builds a throwaway server in `run/server`, writes `config/patchee.cfg` with `runSelfTest=true`, boots `./gradlew runServer` under a 900-second timeout, waits for `[SelfTest] result:`, then greps the expected lines. | That the patched classes load and the features arm on a real server. |
| `Release Engine Tests` | `python3 -m unittest -v test_release` in `.github/scripts`. | That the release engine still behaves. |

The smoke job runs on `ubuntu-24.04` with a 45-minute limit, and it `needs: build`, so it only starts after the build passes. Its server log is uploaded as `patchee-smoke-server-log` on every run, pass or fail.

## The lines the smoke job greps

Taken from `ci.yml:122-130`, the job asserts these nine lines:

| Line |
|---|
| `[DollyFix] Dolly now accepts` |
| `[MattockFix] mattock shovel materials` |
| `[VeinConfig] wrote config/veinminer/` |
| `[VeinConfig] verified:` |
| `[AuroraBreak] armed` |
| `[ArcticFurBreak] armed` |
| `[TeamChunkCap] armed` |
| `[FinalCastleBreak] armed` |
| `[GlassBreak] Blood Arsenal is not installed - skipped` |

Then one more: `[SelfTest] result: [0-9]* passed, 0 failed`.

Three things follow from that list.

- Blood Arsenal is not on the dev runtime, so CI sees the GlassBreak skip line. The `[GlassBreak] armed ...` line only appears on a server that has Blood Arsenal.
- `PollutionVisuals` is not in the list. CI runs a dedicated server, and the feature checks the side before it looks for GregTech, so CI sees `[PollutionVisuals] dedicated server - no client renderer, skipped`. Its client decision is proven by a unit test.
- The self-test grep allows any pass count but requires `0 failed`. A feature that arms and then fails its own check still fails the job.

## `release.yml`

Three jobs: `prepare`, `build-release`, `publish`.

| Job | What it does |
|---|---|
| `prepare` | Full history, write token, Python. Runs the engine. Writes `tag`, `version`, `dry_run`. Uploads `RELEASE_NOTES.md`. |
| `build-release` | Skipped on a dry run. Checks out the tag, sets up both JDKs, runs `./gradlew build --no-daemon`, uploads the plain jar as `release-jar`. |
| `publish` | Skipped on a dry run. Runs `gh release create ... --draft`. |

`publish` always passes `--draft`. So a fully green run does not publish anything; it leaves a draft for a human. The draft rule is on [[Releasing]].

## `security.yml`

It submits the Gradle dependency graph with `gradle/actions/dependency-submission`, so Dependabot alerts have data to work from.

- It is skipped on pull requests.
- CodeQL is deliberately absent. It needs GitHub Advanced Security on private repositories, and the workflow comment says so. Do not add it back without checking that first.

`.github/dependabot.yml` enables the `github-actions` ecosystem only: weekly, grouped, at most 5 open PRs. The Gradle ecosystem is off on purpose — Dependabot cannot resolve the GTNH / RetroFuturaGradle toolchain and would only produce failing runs.

`dependabot-automerge.yml` enables squash auto-merge only when the actor, author and branch all identify Dependabot. It does not bypass CI; auto-merge waits for the required checks.

## When a job is red

| Symptom | Likely cause | What to do |
|---|---|---|
| `Build & Format` fails at Spotless | Formatting drift. | `./gradlew spotlessApply` and commit. |
| `Build & Format` fails at Checkstyle | A wildcard import. | Replace it with explicit imports. |
| `Build & Format` cannot resolve a dependency | The GTNH maven is down, or a pin moved. | Check the pin, then re-run. |
| Smoke job times out | The server never reached the first tick: a mod crash or a missing dependency. | Download `patchee-smoke-server-log` and read `server.log`. |
| Smoke job misses an arm line | A feature skipped because a mod is absent, or a shape changed. | Compare the log with the nine greps above. |
| Smoke job sees `[SelfTest] FAIL` | A real behavioural regression. | The line names the check. Fix the behaviour. |
| `Release Engine Tests` fails | A change to `release.py` without its test, or a changed section order. | Update the test in the same PR. |

The rule for any red job: read the first failure, reproduce it locally with the same command CI ran, then fix the cause. Do not re-run the job hoping it passes. A flaky dependency download is the one exception, and it should be rare enough to notice.

## What green does not mean

A green `ci.yml` means the code compiles, the tests pass, a dev server armed every expected feature, and the release engine still works.

It does not mean the jar is released. It does not mean a stock client was tested. It does not mean a production server was touched. Those are separate steps: [[Releasing]] and [[Server-Staging]].

## See also
[[Self-Test]] · [[Releasing]]
