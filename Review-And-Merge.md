# Review and merge

For a contributor whose branch is ready to go in.

Deeper: [docs/dev/WORKFLOW.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/dev/WORKFLOW.md) and
[docs/dev/STYLE.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/dev/STYLE.md).

The path is the same every time: format, build, push, open a PR, answer two hard reviewers, squash.
Nothing skips a step.

## Before you push

```sh
./gradlew spotlessApply
./gradlew build --no-daemon
```

`spotlessApply` formats the code. `build` compiles, runs the tests, runs Spotless and Checkstyle, and
writes `build/libs/patchee-<version>.jar`.

CI runs `./gradlew spotlessCheck`. If your local format pass was skipped, CI fails on whitespace.

Keep the diff to your change. Spotless can reformat code you did not mean to touch, so revert those
files before you commit.

## Branch names

| Prefix | Use |
|---|---|
| `feat/` | New behaviour |
| `fix/` | A correction |
| `docs/` | Documentation only |
| `test/` | Tests only |
| `chore/` | Build, CI, release plumbing |

One topic per branch. Do not work on `main`. Do not reuse a branch for a second topic; a mixed diff is
hard to review and hard to revert.

## Commit subjects

The release engine reads commit subjects, so the shape matters:

```
<type>(<scope>): <description>
```

| Type | Release section |
|---|---|
| `feat` | Features; forces a minor bump in auto mode |
| `fix` | Bug Fixes |
| `perf` | Performance Improvements |
| `refactor` | Refactoring & Code Quality |
| `docs` | Documentation & Wiki |
| `style` | Code Style & Formatting |
| `test` | Tests & Verification |
| `ci`, `build`, `chore` | Maintenance & CI |

Imperative mood, lower case after the colon, no full stop. One logical change per commit. A `!` after
the type, or a `BREAKING CHANGE:` line in the body, forces a major bump.

## The PR body

Every PR starts with this banner:

```md
> [!NOTE]
> AI-GENERATED CONTENT

### 1. What Was Done
### 2. Why & Context
### 3. Overall Workflow & Project Status
```

Then the substance, in plain English:

- **What Was Done** — the files and the behaviour. No raw diff.
- **Why & Context** — the problem, the rule it satisfies, the alternatives you rejected.
- **Overall Workflow & Project Status** — the stage, what you checked, what is left.
- **Verification** — the exact command and the output you saw: a test name, a matcher result, a log line.
- **Limits** — one sentence each. What a stock client sees. Which mod version is not covered.

Do not write a bare number with a hash for anything except a real issue or PR reference. Write
`Step 2`, `commit 3`, `Topic 4`.

## Review

Two independent reviewers read the PR. A fresh pair every round. Both are hostile and read-only.

| A reviewer checks | A failure looks like |
|---|---|
| Technical claims against the source | A wrong signature, an invented class, a stale line number, a command that does not exist |
| Scope | A file that the PR did not need to touch |
| Artifacts | A report, handover or audit document outside the requested set |
| Policy | A packet, a client requirement, a copied mod, a renamed config key |

A finding is fixed, not argued. Write the fix as a normal commit; do not rewrite history to hide it.
Old approvals do not carry over. An approval counts only for the current head commit.

## Answer a finding

1. Change the code or the doc.
2. Re-run the layer that covers it: `./gradlew test --rerun-tasks`, the matcher tool, or `runServer`.
3. Reply inline with what you changed and the output you saw.

If you think the finding is wrong, say why with a source reference. "It works" is not an answer.

## Merge

Squash only. `main` is unprotected, but a local guard blocks `gh pr merge`. Merge through the REST API
with the reviewed head SHA pinned:

```sh
gh api -X PUT repos/koreaeatsrice/patchee/pulls/<n>/merge \
  -f merge_method=squash -f sha=<head-sha>
```

Read the response back. Confirm `merged: true` and a `merge_commit_sha`. Then delete the branch.

A feature PR does not cut a release. That is [[Releasing]].

## What gets a PR rejected

- A jar that is required on the client, or a new packet or network channel.
- An edit to GregTech's `GTPacketPollution`, or any attempt to hide pollution data.
- Another mod's source, art, sound or jar copied into the repo.
- A report, handover, audit or verdict document. Long scratch text belongs in the PR conversation.
- A renamed config key, or a changed log line the operators grep.
- A transformer that throws instead of catching `Throwable`.
- A bare number with a hash in PR text that is not a real issue or PR.

A PR that breaks one of these is rejected, whatever the intent.

## See also
[[Testing]] · [[CI-And-Workflows]] · [[Releasing]]
