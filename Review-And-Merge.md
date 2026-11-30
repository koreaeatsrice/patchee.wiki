# Review And Merge

One topic per branch, branched from `main`:

```
feat/<slug>    new behaviour
fix/<slug>     a correction
docs/<slug>    documentation only
test/<slug>    tests only
chore/<slug>   build, CI, release plumbing
```

Do not work on `main` directly, and do not reuse a branch for a second topic. A mixed diff is hard to review and hard to revert.

## Commit subjects

The release engine parses commit subjects, so the shape matters:

```
<type>(<scope>): <description>
```

| Type | Where it lands in the notes |
|---|---|
| `feat` | Features, and a minor bump in `auto` mode |
| `fix` | Bug Fixes |
| `perf` | Performance Improvements |
| `refactor` | Refactoring & Code Quality |
| `docs` | Documentation & Wiki |
| `style` | Code Style & Formatting |
| `test` | Tests & Verification |
| `ci`, `build`, `chore` | Maintenance & CI |

A `!` after the type or scope, or a `BREAKING CHANGE:` line in the body, forces a major bump in `auto` mode. An unconventional subject still appears, under Other Changes, but it cannot trigger a minor or major bump on its own.

Keep the subject imperative and lower case after the colon, with no trailing period. One logical change per commit. Do not force-push a branch that is under review unless a reviewer asks for it; an extra commit is easier to follow than a rewritten history.

## The pull request body

It opens with the banner this repository uses, then three sections:

```md
> [!NOTE]
> AI-GENERATED CONTENT

### 1. What Was Done
### 2. Why & Context
### 3. Overall Workflow & Project Status
```

After that, add the verification and the limits. Verification means the exact command and the output you saw: a test name, a matcher `RESULT` line, a log line. Limits means one sentence each, covering what a stock client sees and which mod version is not covered.

Write `Step 2`, `commit 3` or `Topic 4`, not `#2`. A hash sign is reserved for a real issue or pull request reference.

## Review

Two independent reviewers, a fresh pair each round, both hostile and read-only. One checks the technical claims against the source: a wrong signature, an invented class, a stale line number or a command that does not exist is a rejection. The other reads the change against the brief and the repository conventions.

Address the finding in a commit, then run the loop again with a new pair. An approval for an older commit does not count; the approval has to be for the current head.

## Grounds for rejection

| Mistake | Why it fails |
|---|---|
| A refactor mixed into a feature | A reviewer cannot tell which line changed the behaviour. |
| A subject like `update stuff` | It lands in Other Changes and cannot bump the version. |
| One approval | The process needs two, on the live head. |
| A force-push after review | The approval no longer matches the diff. |
| A loose report Markdown | Forbidden. Put it in the pull request conversation. |
| A packet or a client requirement | Both break the optional-client design. See [[Client-And-Server-Sides]]. |

## Merge

`main` is unprotected, but a local guard blocks `gh pr merge`, so merge through the REST API with the reviewed head SHA pinned:

```sh
gh api -X PUT repos/koreaeatsrice/patchee/pulls/<n>/merge \
  -f merge_method=squash -f sha=<head-sha>
```

Squash only. Read the response back and confirm `merged: true` and a `merge_commit_sha`, then delete the branch. A feature pull request does not cut a release; that is [[Releasing]].
