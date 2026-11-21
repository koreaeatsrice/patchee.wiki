# Patchee

Patchee is a server-side coremod for GT:NH 1.7.10.
It fixes other mods at class-load time without editing their jars.
A stock client joins with nothing installed.

### For server owners

- [[Installing-On-Your-Server]] — put the jar in mods, boot once
- [[Configuration]] — one cfg file, one master switch
- [[Feature-List]] — the 17 features and their limits
- [[Troubleshooting]] — symptom, meaning, what to do next

### For players

- [[Client-Is-Optional]] — what a stock client still gets
- [[Feature-List]] — what is fixed, and what is not
- [[Troubleshooting]] — smog, tanks, mattock speed

### For contributors

- [[Building-From-Source]] — JDK 25, one jar, never `-dev`
- [[Adding-A-Feature]] — one class, one key, one README line
- [[Testing]] — unit tests, matcher checks, self-test
- [[Review-And-Merge]] — two hostile reviewers, squash only

### Internals

- [[How-The-Pipeline-Works]] — preInit snapshot, two pipelines, one order
- [[Bytecode-Transformers]] — five transformers, exact byte shapes
- [[Client-And-Server-Sides]] — server-only, both-sides, client-only
- [[Config-And-Toggles]] — how a key becomes a switch
- [[Self-Test]] — first-tick checks, PASS and SKIP
- [[GTNH-Gotchas]] — SRG names, load order, ASM limits
- [[Releasing]] — the tag is the version
- [[CI-And-Workflows]] — build, smoke test, release engine
- [[Server-Staging]] — install, rollback, what stays behind
- [[Licences-And-Clean-Room]] — MIT, no vendored mod source

These pages summarise the [repository docs index](https://github.com/koreaeatsrice/patchee/blob/main/docs/README.md). Where the two differ, the repository wins.
