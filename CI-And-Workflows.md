# CI and workflows

For a maintainer reading a red check. The detailed page is
[CI.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/ops/CI.md).

## The four workflows

| File | Trigger | Purpose |
|---|---|---|
| `ci.yml` | push/PR to `main` | Build, smoke test, release-engine tests. |
| `release.yml` | manual dispatch, tag `v*` | Notes, tagged build, draft release. |
| `security.yml` | push/PR to `main`, weekly | Dependency graph for Dependabot. |
| `dependabot-automerge.yml` | PR event | Squash auto-merge for Dependabot PRs. |

## `ci.yml`

| Job | Does |
|---|---|
| `Build & Format` | JDK 17 + 25, `./gradlew build --no-daemon`, uploads the plain jar. |
| `Server smoke test (self-test must pass)` | Boots a real server with `runSelfTest=true`, waits for the result line, greps the arm lines and `0 failed`. |
| `Release Engine Tests` | `python3 -m unittest -v test_release`. |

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

Blood Arsenal is not on the dev runtime, so CI sees the skip line, not the armed one. `PollutionVisuals` is not in
the list: a dedicated server logs its skip, and its client decision is covered by a unit test.

## When it fails

| Symptom | Cause |
|---|---|
| Spotless | Run `./gradlew spotlessApply`. |
| Checkstyle | A wildcard import. |
| Smoke timeout | The server never reached the first tick; read the artifact log. |
| Missing arm line | A mod is absent, or a shape changed. |
| `[SelfTest] FAIL` | A real regression; the line names the check. |
| Release Engine Tests | A change to `release.py` without its test. |

## Dependabot

Actions only, weekly, grouped. The Gradle ecosystem is off because Dependabot cannot resolve the GTNH toolchain.
Auto-merge does not bypass CI.

## The release workflow in one line

`prepare` runs the engine, `build-release` checks out the tag and builds the plain jar, `publish` runs
`gh release create ... --draft`. A green run does not publish anything. The draft rule is on [Releasing](Releasing).

## See also

- [Releasing](Releasing) — the release workflow.
- [Self-Test](Self-Test) — what the smoke job runs.
- [Testing](Testing) — local layers.
