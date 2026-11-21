# Licences and clean room

For anyone about to copy code. The short rule: **do not copy another mod's source, art, sound or jar into this
repo, including `src/test/resources/`.**

## The licences

| Work | Position |
|---|---|
| Patchee | MIT. A contribution is accepted under MIT. |
| Twilight Forest (1.7.10 and modern) | Code LGPL-2.1-or-later. Modern art CC BY-NC-SA 4.0. Sounds all rights reserved. |
| IC2, GraviSuite | Closed source. |
| GregTech, Forestry, Gendustry, MagicBees, Pam's HarvestCraft | Other people's work. No copying. |

## What Patchee does instead

- It rewrites the bytecode of a mod the user already owns, at class load, and refuses a class it does not
  recognise.
- It reflects on live objects.
- It re-implements published behaviour.

None of these puts the original code in the repo.

## Why the rule is strict

A copied LGPL file would put copyleft on a file that is currently MIT. A copied texture or sound is barred
outright. A copied class file in the test resources is a redistribution.

## Test inputs

Small extracted class files used by a matcher are test inputs, not a redistribution of the mod. Do not add a whole
third-party jar. When a real jar is needed, gate the test on an environment variable, as
`PollutionVisualsRealJarTest` does with `PATCHEE_GREGTECH_JAR`.

## If you are unsure

Do not commit it. Verify the class, field or method with `javap` and re-implement the behaviour instead.

## Reporting

If you believe content in this repo copies your work, open an issue with the file and the original. The maintainer
removes or rewrites it; the project does not argue about provenance.

## See also

- [GTNH gotchas](GTNH-Gotchas) — `javap`.
- [Adding a feature](Adding-A-Feature) — the clean way.
- [Bytecode transformers](Bytecode-Transformers) — patching versus copying.
