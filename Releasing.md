# Releasing

For a maintainer cutting a release.

Deeper: [docs/ops/RELEASING.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/ops/RELEASING.md).

## The version is the tag

There is no version file. `gradle.properties` sets `generateGradleTokenClass = com.jointspaceforce.patchee.Tags` and `gradleTokenVersion = VERSION`. `Patchee.java:117` uses `version = Tags.VERSION`. The GTNH build convention derives `VERSION` from `git describe`, so the tag is the version.

Tags are `vMAJOR.MINOR.PATCH`. `parse_semver` rejects anything else, and `last_tag` skips a non-semver tag instead of crashing (`release.py:125-136`). The latest real tag is `v1.9.0`.

One warning: `docs/ops/RELEASING.md:14` says `v1.9.1` is a real tag. It is not. No such tag exists in the repo or on the remote. Use `v1.9.0` as the example, or name no version at all.

A local build without a tag still produces a jar, but its version is not a release version. The release build checks out the tag, so the published jar carries the tag's version.

## The bump

`calculate_next_version(current, bump, commits)` (`release.py:159-176`):

| Condition, when `bump` is `auto` | Result |
|---|---|
| Any commit is breaking (`!` after the type or scope, or `BREAKING CHANGE:` in the body) | major |
| Otherwise any commit has type `feat` | minor |
| Otherwise | patch |

An explicit `patch`, `minor` or `major` overrides detection. The current version is the last `v*` semver tag, or `0.0.0` if there is none.

With no commits since the tag, the engine exits 1 with `no commits since the last tag — nothing to release`.

## The two engine modes

| Mode | Writes notes | Commits and tags | Use |
|---|---|---|---|
| `--bump auto\|patch\|minor\|major` | Yes | Yes: commit, tag, push `HEAD:main --tags` | The normal release from your machine. |
| `--current-tag vX.Y.Z` | Yes | No | The tag-push path; the tag already exists. |
| `--dry-run` (added to either) | Prints only | No | A preview. Sets the `dry_run` output to `true`. |

Exact commands:

```sh
python .github/scripts/release.py --bump auto --repo koreaeatsrice/patchee
python .github/scripts/release.py --bump auto --dry-run --repo koreaeatsrice/patchee
python .github/scripts/release.py --current-tag v1.2.3 --repo koreaeatsrice/patchee
```

## What the notes look like

Commits come from `git log <since>..HEAD --no-merges`. Merge commits are excluded. A subject with no conventional type still appears, under Other Changes.

Sections are fixed (`SECTION_ORDER`, `release.py:66-77`):

1. Breaking Changes
2. Features
3. Bug Fixes
4. Performance Improvements
5. Refactoring & Code Quality
6. Documentation & Wiki
7. Code Style & Formatting
8. Tests & Verification
9. Maintenance & CI
10. Other Changes

Each line is `- **scope**: description ([sha](url))`. A breaking commit appears in Breaking Changes and again in its type section. Then a `Contributors` section, then a compare link.

`update_changelog` inserts `## [x.y.z] - YYYY-MM-DD` plus the notes above the first existing release heading, leaving `[Unreleased]` on top if it exists.

## The manual sequence

When you run `--bump` by hand, the engine does this for you:

```sh
git add CHANGELOG.md
git commit -m "chore(release): vX.Y.Z"
git tag -a vX.Y.Z -m "Release vX.Y.Z"
git push origin HEAD:main --tags
```

The release commit is `chore(release): ...`, so the next release files it under Maintenance & CI.

## The GitHub Actions path

`release.yml` triggers on two things:

- `workflow_dispatch` with `bump` (`auto`/`patch`/`minor`/`major`, default `auto`) and `dry_run` (boolean, default `false`);
- a push of a tag matching `v*`.

| Job | What it does |
|---|---|
| `prepare` | Full history, write token, Python. Runs the engine. Writes `tag`, `version`, `dry_run`. Uploads `RELEASE_NOTES.md`. |
| `build-release` | Skipped on a dry run. Checks out the tag, sets up both JDKs, runs `./gradlew build --no-daemon`, uploads the plain jar. |
| `publish` | Skipped on a dry run. Creates the release. |

## The release is a draft

`publish` runs:

```sh
gh release create "$TAG" release-assets/*.jar --repo "$REPO" --title "$TAG" \
  --notes-file release-assets/RELEASE_NOTES.md --draft --verify-tag
```

The workflow never publishes it. Open the draft by hand and press Publish release after checking:

- one plain `patchee-<version>.jar` — no `-dev`, no `-sources`, not two jars;
- the tag is `vMAJOR.MINOR.PATCH`;
- the notes carry every expected section and list no commit outside the tag;
- the version agrees with `CHANGELOG.md`.

A draft is wrong when any of those fail. Delete it (`gh release delete <tag> --yes`), delete the tag if the tag itself is wrong, fix the cause, and run the workflow again. Do not hand-edit a draft's notes and publish it: the engine is the source of truth, and the next changelog would disagree.

## Checklist

1. `main` is green: the latest `ci.yml` run, all three jobs.
2. `docs/FEATURES.md`, `docs/SETTINGS.md` and the README feature bullets describe what ships.
3. Preview: `python3 .github/scripts/release.py --bump auto --dry-run --repo koreaeatsrice/patchee`.
4. Run the Release workflow with the bump type and `dry_run = false`.
5. Inspect the draft: one plain jar, the right tag, the expected notes.
6. Publish. Delete any earlier wrong draft.
7. Stage the jar: see [[Server-Staging]].
8. Verify the banner version and `[SelfTest] result: N passed, 0 failed` if you ran it.

Do not tag by hand and do not edit `CHANGELOG.md` by hand for a release.

## Engine tests

```sh
python3 .github/scripts/test_release.py
```

They cover semver parsing, explicit and automatic bumps, categorisation, note generation, contributor folding, changelog insertion and `last_tag`. CI runs the same file through `python3 -m unittest -v test_release` in the `release-engine-tests` job. If you change `release.py`, change the test in the same PR.

## See also
[[CI-And-Workflows]] · [[Server-Staging]]
