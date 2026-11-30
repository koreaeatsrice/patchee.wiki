# Releasing

No file holds the version. `gradle.properties` sets `generateGradleTokenClass` to `com.jointspaceforce.patchee.Tags` and `gradleTokenVersion` to `VERSION`, and `Patchee.java` uses `version = Tags.VERSION`. The GTNH build derives `VERSION` from `git describe`, so the tag is the version.

Tags are `vMAJOR.MINOR.PATCH`. `parse_semver` rejects anything else, and `last_tag` skips a non-semver tag instead of crashing. A local build without a tag still produces a jar, but its version is not a release version; the release build checks out the tag, so the published jar carries the tag's number.

## The engine

`.github/scripts/release.py` has two modes:

```sh
python .github/scripts/release.py --bump auto|patch|minor|major [--dry-run] --repo owner/name
python .github/scripts/release.py --current-tag v1.2.3 --repo owner/name
```

`--bump` works out the next version from the commits since the last tag, writes `RELEASE_NOTES.md`, updates `CHANGELOG.md`, commits, tags and pushes. `--current-tag` is the `v*` tag path: the tag exists already and the engine only writes notes. `--dry-run` prints the notes and sets the `dry_run` output without committing, tagging or pushing.

With `auto`, a breaking commit gives a major bump, otherwise any `feat` gives a minor, otherwise patch. An explicit type overrides detection. With nothing since the tag, the engine exits 1 and says so.

Merge commits are dropped from the log. Each subject is parsed with `CONVENTIONAL_PATTERN`, and an unconventional subject still appears under Other Changes with its raw text. The subject is what the notes show, so [[Review-And-Merge]] is strict about it.

## The notes

The section order is fixed: Breaking Changes, Features, Bug Fixes, Performance Improvements, Refactoring & Code Quality, Documentation & Wiki, Code Style & Formatting, Tests & Verification, Maintenance & CI, Other Changes. Each line reads `- **scope**: description ([sha](url))`. A breaking commit appears twice, in Breaking Changes and in its type section, and then come Contributors and a Full changelog compare link. Contributors come from author identity, and only retired identities with hard evidence are folded into another handle.

The commit step is:

```sh
git add CHANGELOG.md
git commit -m "chore(release): vX.Y.Z"
git tag -a vX.Y.Z -m "Release vX.Y.Z"
git push origin HEAD:main --tags
```

`main` is unprotected, so the push succeeds. The release commit is itself a `chore(release)`, which the next release files under Maintenance & CI.

## The workflow

`release.yml` runs on a manual dispatch with `bump` and `dry_run` inputs, or on a push of a `v*` tag.

| Job | What it does |
|---|---|
| `prepare` | Runs the engine, writes `tag`, `version` and `dry_run`, uploads `RELEASE_NOTES.md`. |
| `build-release` | Skipped on a dry run. Checks out the tag, sets up both JDKs, builds, uploads the plain jar. |
| `publish` | Skipped on a dry run. Creates the release with `--draft --verify-tag`. |

A green run publishes nothing. The release is a draft, and someone has to open it and press Publish.

## Drafts

A draft is there to be thrown away or published, nothing more. Delete one that is wrong and publish one that is right.

Delete it when it carries a `-dev` or `-sources` jar, or more than one jar; when the tag is not `vMAJOR.MINOR.PATCH`; when the notes miss a section or name a commit outside the tag; or when the version disagrees with `CHANGELOG.md`. Fix the cause and run the workflow again. Do not hand-edit a draft's notes and publish it, because the next changelog would disagree with the release.

## Checklist

`main` is green on all three `ci.yml` jobs. `docs/FEATURES.md`, `docs/SETTINGS.md` and the README bullet describe what ships. A dry run is optional. Then run the Release workflow, inspect the draft for one plain jar and the right tag, and publish it. Stage the jar with [[Server-Staging]] afterwards and confirm the banner names the new version.

Do not tag by hand, and do not edit `CHANGELOG.md` by hand for a release. `python3 .github/scripts/test_release.py` covers the engine, and CI runs the same file through `python3 -m unittest -v test_release`.
