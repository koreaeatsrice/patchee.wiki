# Licences and clean room

For anyone about to copy code.

Deeper: [docs/ops/GTNH-INTERNALS.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/ops/GTNH-INTERNALS.md) — the section on licences.

Patchee is MIT. Everything it patches belongs to someone else. The rules on this page keep those two facts apart.

## The licences

| Work | Position |
|---|---|
| Patchee | MIT. A contribution is accepted under MIT. |
| Twilight Forest (1.7.10 and modern) | Code LGPL-2.1-or-later. Modern art CC BY-NC-SA 4.0. Sounds all rights reserved. |
| IC2, GraviSuite | Closed source. |
| GregTech, Forestry, Gendustry, MagicBees, Pam's HarvestCraft | Other people's work. No copying. |

## The clean-room rule

From `AGENTS.md:47-50`, quoted in full:

> **Clean-room only.** Never copy Twilight Forest, IC2, GraviSuite, GregTech or Pam's source code, art or sound into this repo. A patch may rewrite the bytecode of a mod the user already owns, or re-implement published behaviour. It may not vendor the original. Extracted class files used as matcher fixtures under `src/test/resources/finalcastlebreak/` are test inputs, not a redistribution; never add a mod jar.

Three things follow from that.

- **Rewrite, do not vendor.** A transformer changes bytecode at class load and refuses a class it does not recognise.
- **Reflect, do not copy.** Read a live object's fields and methods instead of holding the original source.
- **Re-implement.** Write the published behaviour again from what the game does.

None of these puts the original code in the repo.

## The fixture exception

Extracted class files used by a matcher are test inputs, not a redistribution. The exception is narrow:

- The files sit under `src/test/`, one fixture per matcher.
- A whole third-party jar is never committed.
- When a test needs a real jar, it is gated on an environment variable. `PollutionVisualsRealJarTest` uses `PATCHEE_GREGTECH_JAR`; without that variable the test skips.

A copied class file outside that folder is a redistribution, not a fixture.

## Agent artifacts

An agent artifact is any report, handover, audit, verdict or summary written outside the repo's own docs. It is never committed (`AGENTS.md:44-46`):

- No review/ or reports/ folder.
- No loose report, handover, audit or summary Markdown at the repo root.
- Long-form scratch stays in the PR conversation.

A commit in the history already removed stale handover reports from review/. Do not recreate that folder.

## Why the rule is strict

A copied LGPL file would put copyleft on a file that is currently MIT. A copied texture or sound is barred outright. A copied class file in the test resources is a redistribution.

## If in doubt

- Open the class with `javap` and read its shape; do not guess a name.
- Re-implement the behaviour instead of pasting the source.
- Leave the jar out and gate the test on an environment variable.
- Do not commit it. Ask in the PR if the answer is still unclear.

If you believe content in this repo copies your work, open an issue with the file and the original. The owner removes or rewrites it; the project does not argue about provenance.

## See also

[[Adding-A-Feature]] · [[GTNH-Gotchas]]
