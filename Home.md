# Patchee

Patchee is a server-side add-on for Minecraft 1.7.10 / GT:New Horizons. It changes how other mods behave by
rewriting their bytecode at class-load time or by adjusting their live objects, without editing their jars. Players
join with a stock client and install nothing.

## Start here

### For server owners

- [[Installing-On-Your-Server]] — the jar, the mods folder, the first boot.
- [[Configuration]] — the config file, the master switch, restarts.
- [[Troubleshooting]] — symptom, cause, fix.
- [[Feature-List]] — what each switch turns on.

### For players

- [[Client-Is-Optional]] — what a client copy adds, and what it never adds.
- [[Feature-List]] — what changes in game.

### For contributors

- [[Building-From-Source]] — JDK, Gradle, first build.
- [[Adding-A-Feature]] — one worked feature, start to finish.
- [[Testing]] — the four test layers.
- [[How-The-Pipeline-Works]] — `Feature`, `Step`, `Outcome`, decorators.

### Internals

- [[Bytecode-Transformers]] — the coremod and the five class patches.
- [[Client-And-Server-Sides]] — the side mechanics in detail.
- [[Self-Test]] — what `runSelfTest=true` checks.
- [[GTNH-Gotchas]] — obfuscated names, load order, `javap`.
- [[Licences-And-Clean-Room]] — the copying rule.

## The rules in one line

Pollution data always reaches the client; the client jar is always optional; nothing from another mod is copied into
the repo. The full rule set is [AGENTS.md](https://github.com/koreaeatsrice/patchee/blob/main/AGENTS.md).

## Source

The repository is [koreaeatsrice/patchee](https://github.com/koreaeatsrice/patchee). The wiki mirrors the repo docs;
where they differ, the repo wins.
