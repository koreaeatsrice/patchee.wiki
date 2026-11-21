# Releasing

For the maintainer. The detailed page is
[RELEASING.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/ops/RELEASING.md).

## The version is the tag

There is no version file. `Patchee.java` uses `Tags.VERSION`, which the GTNH build derives from `git describe`. Tags
are `vMAJOR.MINOR.PATCH`, for example `v1.9.1`.

## Bumps

`release.py` reads commits since the last tag and, in `auto` mode:

| Commits | Bump |
|---|---|
| any breaking (`!` or `BREAKING CHANGE:`) | major |
| otherwise any `feat` | minor |
| otherwise | patch |

An explicit `patch`, `minor` or `major` overrides it. A subject with no Conventional Commit type still appears under
Other Changes but cannot trigger a minor or major bump.

## What the engine does

`--bump` writes `RELEASE_NOTES.md`, updates `CHANGELOG.md`, commits `chore(release): vX.Y.Z`, tags, and pushes
`HEAD:main --tags`. `--current-tag` is the tag-push path and only writes notes. `--dry-run` stops before any commit.

The notes group commits in a fixed order: breaking changes, features, fixes, performance, refactoring, docs, style,
tests, maintenance, other. Each line links the commit SHA. A contributors section and a compare link follow.

## The workflow

`release.yml` runs three jobs: `prepare`, `build-release` (checks out the tag), `publish`. Publish runs:

```sh
gh release create "$TAG" release-assets/*.jar --title "$TAG" \
  --notes-file release-assets/RELEASE_NOTES.md --draft --verify-tag
```

The release is a draft. The workflow never publishes it.

## Draft rule

Delete a wrong draft; publish one correct release. A draft is wrong if it has a `-dev` or sources jar, more than one
jar, a bad tag, missing sections, or a version that disagrees with `CHANGELOG.md`. Delete it, delete the tag if the
tag is wrong, fix the cause, run again. Do not hand-edit a draft and publish it.

## Checklist

1. `main` is green.
2. Features and settings docs describe what ships.
3. Run the Release workflow with the bump type.
4. Inspect the draft.
5. Publish.
6. Stage the jar and verify the banner and the self-test.

## See also

- [CI and workflows](CI-And-Workflows) — the jobs.
- [Installing on your server](Installing-On-Your-Server) — staging.
- [Building from source](Building-From-Source) — the jar.
