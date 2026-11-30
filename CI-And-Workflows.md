# CI And Workflows

The build and the smoke test are the two workflows that stop a bad change. The other two keep the repository tidy.

| File | Trigger | Purpose |
|---|---|---|
| `ci.yml` | Push to `main`, pull request to `main` | Build, smoke test, release engine tests. |
| `release.yml` | Manual dispatch, tag `v*` | Prepare notes, build the tag, open a draft release. |
| `security.yml` | Push or pull request to `main`, weekly cron at `0 6 * * 1` | Submit the Gradle dependency graph for Dependabot alerts. |
| `dependabot-automerge.yml` | Pull request event | Enable squash auto-merge for a genuine Dependabot pull request. |

## The jobs in ci.yml

| Job | What it does |
|---|---|
| `Build & Format` | Validates the wrapper, sets up JDK 17 and JDK 25, runs `./gradlew build --no-daemon`, and uploads the jars from `build/libs/` without the `-dev` and `-sources` ones. |
| `Server smoke test (self-test must pass)` | Builds a throwaway server in `run/server`, writes `config/patchee.cfg` with `runSelfTest=true`, boots `./gradlew runServer` under a 900-second timeout, waits for `[SelfTest] result:`, then greps the expected lines and `0 failed`. |
| `Release Engine Tests` | Runs `python3 -m unittest -v test_release` in `.github/scripts`. |

## The lines the smoke job greps

- `[DollyFix] Dolly now accepts`
- `[MattockFix] mattock shovel materials`
- `[VeinConfig] wrote config/veinminer/`
- `[VeinConfig] verified:`
- `[AuroraBreak] armed`
- `[ArcticFurBreak] armed`
- `[TeamChunkCap] armed`
- `[FinalCastleBreak] armed`
- `[GlassBreak] Blood Arsenal is not installed - skipped`

Blood Arsenal is not on the dev runtime, so the skip form is what CI sees; the armed form only appears on a server that has it. The same job also asserts `[SelfTest] result: <n> passed, 0 failed`, so a feature that arms and then fails its own check still fails the job.

`PollutionVisuals` is deliberately absent from that list. CI runs a dedicated server, and the feature checks the side before it looks for GregTech, so the only line it can produce there is `[PollutionVisuals] dedicated server - no client renderer, skipped`. Its client decision is proven by `PollutionVisualsTest` instead.

## When the smoke job goes red

Usually one of these. The server never reached the first tick, because a mod crashed or a dependency is missing. A feature armed differently because a dev-runtime pin changed. Or someone edited a log line without updating the workflow, which is the failure this list exists to prevent.

Download the `patchee-smoke-server-log` artifact and read `server.log` before changing code. A timeout is not the same bug as a missing arm line, and the log says which one you have.

## Release and security

`release.yml` has three jobs and ends with `--draft`, so a successful run publishes nothing. The full process, including what makes a draft wrong, is on [[Releasing]].

`security.yml` submits the Gradle dependency graph so Dependabot has data, and it is skipped on pull requests. CodeQL is absent on purpose: it needs GitHub Advanced Security on private repositories.

`.github/dependabot.yml` covers the `github-actions` ecosystem only, weekly, grouped, with at most five open pull requests. The Gradle ecosystem is off because Dependabot cannot resolve the GTNH toolchain and would only produce failing runs. `dependabot-automerge.yml` enables squash auto-merge when the actor, the author and the branch all identify Dependabot, and it does not bypass required checks.
