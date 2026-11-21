# Installing on your server

For a server owner doing this once. It takes about two minutes.

Patchee runs on the server. Players need nothing to join. A player who wants the same behaviour on their own game
can install the same jar, but it is optional ([Client Is Optional](Client-Is-Optional)).

## 1. Get the jar

Open the [Releases page](https://github.com/koreaeatsrice/patchee/releases), pick the newest release, and download
`patchee-<version>.jar` from **Assets**.

Do not pick a file with `-dev` in its name. That one is for development.

## 2. Put it in `mods`

The server folder has a `mods` folder next to `server.properties`. On a hosting panel, use the file manager.

Drop the `.jar` in. Do not unzip it; a `.jar` is already the finished mod file. If two `patchee-...` files are
there, delete the older one. Two jars with the same mod id stop the server from starting.

## 3. Restart

Stop the server, then start it. Do not use "reload": Patchee loads at boot.

## 4. Check the log

Open `logs/latest.log` and search for `patchee`. You should see a banner like:

```
[patchee] Patchee <version> — enabled=true dollyFix=true ... selfTest=false
```

Then one line per feature that found its target, for example:

```
[DollyFix] Dolly now accepts 3 bee-housing class(es)
[MattockFix] mattock shovel materials 3 -> 6 (+3)
[TeamChunkCap] armed — every team is capped at 1500 claimed / 500 loaded chunks in total
[GlassBreak] armed - a player wearing 1 or more armour piece(s) is not cut by glass
```

A line ending `not installed — skipped` is normal: that mod is not in your pack.

A line ending `failed — ... left unchanged` means the other mod changed shape. Patchee stepped aside so the server
still starts. Update Patchee first; if it persists, send the log.

## 5. Optional: run the self-test

In `config/patchee.cfg` set `B:runSelfTest=true`, restart once, and look for:

```
[SelfTest] result: 27 passed, 0 failed
```

The total depends on installed mods: 27 on the GTNH pack with VeinMiner, 22 without it. A missing mod gives a
`SKIP`, never a `FAIL`. Set it back to `false` afterwards.

## What the client sees

Nothing changes on a stock client. It keeps the tank debuffs, the old Twilight Forest break speed and GregTech's
pollution smog, because the server still sends the real pollution number. The F7 overlay is the one feature that
only exists on a client with Patchee.

## Undo

Delete the `patchee` jar from `mods` and restart. No world data was migrated and no block or item was added.

## After a pack update

A GTNH pack update replaces the `mods` folder, so Patchee disappears. Reinstall the newest jar and check the log
again.

## See also

- [Configuration](Configuration) — the settings file.
- [Troubleshooting](Troubleshooting) — a boot that fails.
- [Server staging](https://github.com/koreaeatsrice/patchee/blob/main/docs/ops/SERVER-STAGING.md) — updates and
  rollback.
