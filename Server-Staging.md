# Server Staging

The jar comes from the published release page, and the plain one is the only one to take.

## Installing an update

Download the jar. Stop the server, because Patchee loads at boot and a reload will not pick up a new file. Move the old `mods/patchee-*.jar` into `mods/backup/` if you keep backups. Put exactly one `patchee-<version>.jar` in `mods/`, and start the server.

## After the boot

Read `logs/latest.log`. The banner names the version and then lists each switch. After it come the arm lines for the mods you actually run, and, if you asked for it, `[SelfTest] result: N passed, 0 failed`.

For a first install after a pack update, run the self-test once; [[Self-Test]] has the steps. A SKIP is a missing mod, and a FAIL names the check that failed.

## A pack update removes Patchee

Pack updates replace the `mods` folder wholesale, so put the newest jar back every time. `config/patchee.cfg` survives in `config/`, but the pack can replace GregTech's config, so check the pollution lines again after an update, since Patchee will rewrite them on the next boot.

## Before you touch the box

Do not drop a second jar in `mods` to be safe. Do not edit a released jar, and do not patch a third-party jar on disk. Do not copy a `-dev` jar to a production server. Do not restart the server as part of a docs or feature change; staging is its own operation, done by whoever runs the box.

## Rolling back

The jar is the only thing that has to change. Stop the server, move the new jar out of `mods/` or into `mods/backup/`, move the previous one back in, and start. The banner names the restored version, or no banner appears at all if you rolled back to not installed.

With no backup jar, delete Patchee from `mods` and restart. The server returns to stock behaviour: no world data is migrated and no block or item is removed, because Patchee registers none. `config/patchee.cfg` can stay, since nothing reads it while the jar is absent.

Some files stay behind even then, and [[Installing-On-Your-Server]] lists them.
