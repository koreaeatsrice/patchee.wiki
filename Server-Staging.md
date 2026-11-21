# Server staging

For an operator putting a built jar on the GTNH server.

Deeper: [docs/ops/SERVER-STAGING.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/ops/SERVER-STAGING.md).

## The artifact

Take the plain `patchee-<version>.jar` from the published GitHub release.

- Not the `-dev` jar. That one is a development artifact.
- Not a jar you built on the server. The release page is the only source.
- The file name carries the version, so the banner can be checked against it.

## The install sequence

```sh
# 1. download the jar from the release page
# 2. stop the server
mkdir -p mods/backup
mv mods/patchee-*.jar mods/backup/     # keep the jar being replaced
cp ~/patchee-<version>.jar mods/       # exactly one jar in mods/
# 3. start the server
```

Patchee loads at boot. A reload does not pick up a new jar.

## Why two jars abort the boot

FML sees the same `modid` twice and stops with a duplicate-mod error before the game starts. There is no "last one wins". That is why the step above moves the old jar out before the new one goes in.

Check before starting:

```sh
ls mods/patchee-*.jar     # must print exactly one line
```

## What a healthy boot logs

Read `logs/latest.log` and look for:

- the banner, which names the version: `[patchee] Patchee <version> — enabled=...`;
- the arm lines for the mods you actually run;
- `[SelfTest] result: N passed, 0 failed`, if you ran the self-test.

A missing arm line for a mod you do not have is normal. A missing banner is not: the jar did not load.

## First install after a pack update

A GTNH pack update replaces the `mods/` folder, so Patchee disappears. Reinstall the newest jar after every pack update.

Then run the self-test once:

1. set `B:runSelfTest=true` in `config/patchee.cfg`;
2. restart the server;
3. read the result line and any `FAIL`;
4. set the key back to `false`.

A `SKIP` is a missing mod, not a failure. A `FAIL` is a real problem, and the line names the check.

`config/patchee.cfg` survives in `config/`, but the pack can replace GregTech's config, so re-check the pollution lines after an update.

## Restarting

The repo documents no restart command. It says "stop the server" and "start the server", and nothing else.

So use whatever your server already uses — your init script, your panel, your console. Do not use "reload". A reload does not re-read `config/patchee.cfg`, does not re-run the transformers, and does not load a new jar.

## Rollback

The jar is the only thing that has to change.

```sh
# 1. stop the server
mv mods/patchee-<version>.jar mods/backup/
mv mods/backup/patchee-<old-version>.jar mods/
# 2. start the server
```

Then confirm the banner names the restored version, or that no `[patchee]` banner appears if you rolled back to "not installed".

With no backup jar, delete Patchee from `mods/` and restart. The server returns to stock behaviour. No world data is migrated and no block or item is removed, because Patchee registers none. `config/patchee.cfg` can stay; it is ignored when the jar is absent.

## What rollback does not undo

| File | State after rollback | What to do |
|---|---|---|
| `config/GregTech/Pollution.cfg` | Still holds Patchee's rewritten values. A timestamped `.bak` sits next to it. | Restore the `.bak` and restart for the previous values. |
| `config/GregTech/Client.cfg` | Same. Rewritten by `PollutionPreload` and by `PollutionVisualsFeature` at `postInit`. | Restore the `.bak` and restart. |
| `config/veinminer/general.cfg` and `tools-and-blocks.json` | Still hold Patchee's generated values. There is no `.bak`; both files are generated in full on every boot. | VeinMiner accepts its own settings again once Patchee stops rewriting them. Edit by hand if you need to. |
| `config/patchee.cfg` | Keeps the last values. | Nothing. Harmless. |

## Do not

- Do not drop a second Patchee jar in `mods/` "just in case". The boot aborts.
- Do not edit a released jar.
- Do not patch a third-party jar on disk. Patchee does its work at class load.
- Do not restart the server as part of a docs or feature PR. Staging is a separate operation.
- Do not copy a `-dev` jar to a production server.

## See also
[[Installing-On-Your-Server]] · [[Releasing]]
