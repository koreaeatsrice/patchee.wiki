# Installing On Your Server

Patchee is one file in `mods/`. A stock client needs nothing, and there is nothing to type in game. Every switch ships on, so the first boot after you copy the jar in is the whole install.

## Get the jar

Open the [releases page](https://github.com/koreaeatsrice/patchee/releases) and take the newest release. Under Assets, the plain jar is the one to take, named like `patchee-v1.10.3.jar` for that release. Anything with `-dev` in the name is a programmer's build and can behave differently.

Do not unzip the file. A `.jar` is already the finished mod.

## Stop the server before you copy it in

FML loads coremods once, at boot. A jar dropped into a running server does nothing until the next start, and a reload will not pick it up either.

## One jar, in the mods folder

The `mods` folder sits next to `server.properties`. On a hosting panel, open the file manager and go into `mods`.

If a `patchee-*.jar` is already there, move the old one out first, to `mods/backup/` if you keep backups. Two Patchee jars in `mods` make FML see the same modid twice and the boot stops with a duplicate mod error, so leave exactly one file.

## Start it and read the log

Search `logs/latest.log` for `patchee`. The first line names the version and then lists every switch as `name=true`, ending with `selfTest=false`. Then you get one line per fix that found its target:

```
[DollyFix] Dolly now accepts 3 bee-housing class(es)
[MattockFix] mattock shovel materials 3 -> 6 (+3)
[VeinConfig] wrote config/veinminer/general.cfg + tools-and-blocks.json (blocks=4, cap=64, radius=20, autodetect=off)
[GlassBreak] armed - a player wearing 1 or more armour piece(s) is not cut by glass, and Chisel's Transparent Technical Block never cuts; bleeding potion id 121
```

A line that says a mod is not installed is normal on a pack without it. The fix does nothing and the server starts anyway. The same goes for `[PollutionVisuals] dedicated server - no client renderer, skipped`, which a dedicated server always logs.

A line that ends in `left unchanged` is the other kind of message: the patched mod changed shape, so Patchee left it alone. See [[Troubleshooting]].

## Run the self-test once

After a fresh install or a pack update, set `runSelfTest=true` in `config/patchee.cfg` and restart. The log ends with:

```
[SelfTest] result: N passed, 0 failed
```

The total depends on which mods are installed. What matters is `0 failed`. A SKIP is a missing mod, not a failure. Set the key back to `false` afterwards; leaving it on costs a tick per boot and adds log lines.

## After a pack update

A pack update replaces `mods`, so Patchee disappears with it. Put the newest jar back, start the server, and run the self-test once to confirm the fixes still find their targets on the new pack.

## Undo it

Stop the server, delete the jar from `mods`, start it. The server is back to stock behaviour.

A few files stay behind, because Patchee had already written them. `config/GregTech/Pollution.cfg` and `config/GregTech/Client.cfg` each have a timestamped `.bak` next to them if you want the old values back. `config/veinminer/` has no backup; VeinMiner will use whatever is in there once Patchee stops rewriting it. `config/patchee.cfg` can stay, since nothing reads it without the jar.
