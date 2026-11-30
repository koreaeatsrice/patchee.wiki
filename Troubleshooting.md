# Troubleshooting

Search `logs/latest.log` for `patchee` first, then for the feature name in brackets. A line naming a mod you do not run is normal, and that fix stays off.

| What you see | What it means | What to do |
|---|---|---|
| Patchee is not in the in-game mod list | The game never loaded the file. | Check the jar is in the server's `mods`, has no `-dev` in its name, and is a `.jar` rather than a file in a zip. Restart fully. |
| The log says nothing about `patchee` | Same as above. | Same checks. A reload will not help. |
| `[DollyFix]` or `[MattockFix]` names a mod as not installed | That mod is not in your pack. | Nothing. The fix does nothing. |
| A line ends in `left unchanged` | The other mod changed shape, so Patchee left it as it ships. | Update Patchee. If it still fails, send the log. |
| The mattock still digs sand slowly | The switch is off, or your client has no Patchee. The speed is measured on the client. | Check `enableMattockFix=true`, and put the jar on your client for the speed. Existing mattocks need no re-craft. |
| The Dolly refuses an apiary | The switch is off, or the block is not supported. | Check `enableDollyFix=true`. Natural hives and the multi-block Alveary are left out on purpose. |
| Carrying a tank still gives debuffs | A client without Patchee keeps GregTech's own four effects and its timer, up to ten minutes after you put the tank down. | Install the jar on your client. On a Patchee client, check `enableSuperTankFix=true`. |
| VeinMiner still mines everything | The switch is off, or VeinMiner is not installed. Hand edits in `config/veinminer/` do not stick. | Check `enableVeinConfig=true`, restart, and look for `[VeinConfig] wrote`. |
| `[VeinConfig] MISMATCH` | Patchee wrote the settings but VeinMiner's live values differ. | Update Patchee. If it stays, send the log. |
| A team claims more than one member's limit | The rule is off, or ServerUtilities is not installed. | Check `enableTeamChunkCap=true` and look for `[TeamChunkCap] armed`. |
| `[TeamChunkCap]` says the class has a shape this patch does not know | A different ServerUtilities build, so nothing was applied. | Update Patchee. The line names the shape it found. |
| Smog still shows on a Patchee client | The switch is off there, or GregTech is missing. | Check `enablePollutionNoVisuals=true` and look for `[PollutionVisuals] armed`. |
| A player without Patchee still sees smog | Expected. The server sends the real number to every client. | Nothing. They can install the jar. |
| Grass or water still tinted | Only `enablePollutionNoVisuals` empties the tint tables; `enablePollutionNoNegatives` covers fog and particles. | Turn the visuals switch on and restart the client. |
| Sorter hotkeys do nothing in the Fish Trap | The switch is off, or InventoryBogoSorter is missing. | Check `enableFishTrapMoves=true`. Middle-click sorting needs the client copy. |
| Two `patchee-` files in `mods` | It was installed twice. | Delete the older one. One modid twice aborts the boot. |
| The server will not start after installing | Wrong file, or the wrong pack version. | Delete the jar and start again. The server comes back stock. |
| It worked, then a pack update broke it | The update replaced `mods`. | Install the newest Patchee and run the self-test. |

## What to send with a bug report

Send four things, copied rather than retyped: the jar name in `mods`, which is the version; your GTNH version from the main menu; about twenty lines of `logs/latest.log` around the first `patchee` hit; and what you did right before it broke.

Send it to the [issues page](https://github.com/koreaeatsrice/patchee/issues), or hand it to whoever runs the server. Copy the text, because a screenshot of a log is hard to search.
