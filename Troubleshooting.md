# Troubleshooting

For an owner or player with a symptom. The full table is
[here](https://github.com/koreaeatsrice/patchee/blob/main/docs/guide/TROUBLESHOOTING.md).

| What you see | What it means | What to do |
|---|---|---|
| Patchee is not in the mod list | The game did not load the jar. | It must be in the **server's** `mods`, named without `-dev`, and be a `.jar`. |
| The log says nothing about `patchee` | Same. | Fix the placement, then restart fully, not "reload". |
| `[Something] ... not installed — skipped` | That mod is not in the pack. | Nothing. Normal. |
| `... failed — ... left unchanged` | The other mod changed shape. Patchee stepped aside and the server still starts. | Update Patchee. If it persists, send the log. |
| The mattock still digs sand slowly | The switch is off, or Patchee is old. | Check `enableMattockFix=true`. Existing mattocks fix themselves. |
| The Dolly refuses an apiary | Switch off, or an unsupported block. | Check `enableDollyFix=true`. Natural hives and the Alveary are excluded on purpose. |
| A carried tank still makes me sick | You are on a client without Patchee, so your screen still applies the effects. | The fix is server-side; a client copy clears your screen too. |
| VeinMiner mines everything | The switch is off, or you edited `config/veinminer/` by hand. | Set `enableVeinConfig=true`; never hand-edit that folder. |
| A player without Patchee still sees smog | Expected. The server sends the real number. | Nothing to fix. Hiding it needs the client jar. |
| The server will not start after an update | Two Patchee jars, or a pack update removed a dependency. | Keep exactly one `patchee-*.jar`; read the crash report. |
| Fish Trap sorting does nothing | Middle-click sorting needs Patchee on the client; the move hotkeys do not. | Install the same jar on the client for sorting; the server jar is enough for space/alt/ctrl-click. |
| The enriched fertilizer recipe is missing in NEI | NEI's cache still holds the old pages, or the client has no Patchee. | Crafting works on the server; a client with Patchee drops the cache on join. |
| `[VeinConfig] MISMATCH` | Patchee wrote the settings but VeinMiner's live values differ. | Update Patchee; if it persists, send the log. |
| The F7 overlay still marks lit blocks | The client has no Patchee, or `enableLightOverlayTweak=false`. | That feature is client-only; check the key on the client. |

## The first three things to check

1. Exactly one `patchee-*.jar` in `mods`, not `-dev`.
2. `B:enabled=true` in `config/patchee.cfg`.
3. A full restart, not a reload.

## Getting help

Send `logs/latest.log` and the Patchee version from the banner. The banner line names every feature's switch state
and is the fastest way to see whether a feature was even on.

## See also

- [Installing on your server](Installing-On-Your-Server) — placement and first boot.
- [Configuration](Configuration) — the restart rule.
- [Feature list](Feature-List) — which switch controls what.
