# Licences And Clean Room

Patchee is MIT. Everything it patches belongs to someone else, and the two licences have to stay apart.

| Work | Position |
|---|---|
| Patchee | MIT. A contribution is accepted under MIT. |
| Twilight Forest, 1.7.10 and modern | Code LGPL-2.1-or-later. The modern mod's art is CC BY-NC-SA 4.0, and its sounds are all rights reserved. The GTNH 1.7.10 fork follows the same split. |
| IC2, GraviSuite | Closed source. |
| GregTech, Forestry, Gendustry, MagicBees, Pam's HarvestCraft | Other people's work. No copying. |

## The clean-room rule

Never copy another mod's source, art or sound into this repository. A patch may rewrite the bytecode of a jar the user already owns, or reimplement published behaviour. It may not vendor the original.

A transformer changes bytecode at class load and refuses a class it does not recognise, so the original bytes are what ships to anyone who does not run Patchee. Reflection reads a live object's fields and methods instead of holding a copy of the source. And a reimplementation is written from what the game does, not pasted from a repository.

## The fixture exception

The extracted class files under `src/test/resources/finalcastlebreak/` are inputs for the byte matcher, not a redistribution of the mod. The exception is narrow: the files sit under `src/test/`, one fixture per matcher, and a whole third-party jar is never committed. When a test needs a real jar, it is gated on an environment variable, the way `PollutionVisualsRealJarTest` uses `PATCHEE_GREGTECH_JAR` and skips without it. A copied class file outside that folder is a redistribution, not a fixture.

## Loose reports stay out of the repo

A review, handover, audit, verdict or summary written outside the repository's own docs is never committed: no `review/` or `reports/` folder, no loose report Markdown at the root. Long-form scratch belongs in the pull request conversation, where it can be read next to the diff.

## Why it is strict

A copied LGPL file would put copyleft on a file that is currently MIT, which is a licence change nobody agreed to. A copied texture or sound is barred outright no matter which licence it came with. A copied class file in the test resources is a redistribution even if it only exists to make a matcher pass.

## If you are unsure

Open the class with `javap` and read its shape rather than guessing at a name. Reimplement the behaviour instead of pasting the source. Leave the jar out and gate the test on an environment variable. If the answer still is not clear, ask in the pull request before you commit.

If you believe something in this repository copies your work, open an issue with the file and the original. The owner removes or rewrites it.
