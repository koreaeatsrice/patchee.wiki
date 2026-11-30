# Client Is Optional

You never have to install anything to join. Patchee runs on the server, and a stock client is the normal case rather than a workaround. A change that made the jar required on the client would be rejected, because the person running the server cannot ask every player to install a mod.

## What changes on your screen

| With Patchee on your client | Without it |
|---|---|
| A filled Super Tank or Super Chest gives no hunger, slow legs, slow mining or weakness. | GregTech's own four effects while you carry it, fading on GregTech's timer, up to ten minutes after you put it down. |
| NEI's F7 overlay marks only pitch-dark blocks. | NEI's fixed light levels, so it marks more blocks than can really spawn. |
| Sand and snow break at shovel speed with a mattock. | The old slow speed. The drops already work, because the server decides those. |
| Aurora blocks, Weathered Deadrock and the castle set break in ten ticks after the Snow Queen. | Plain 1.7.10 speed, with no mismatch: the server accepts the slower break. |
| GregTech's smog, fog, particles and plant tints are not drawn. | They are drawn when pollution is high enough, because the server sends the real value to you. |
| Middle-click sorts the Fish Trap's output slots. | Plain shift-click still works. The move keys work from the server jar. |
| The Quantum Chestplate rises and sinks at the same speed, and sneak plus jump holds your height. | Your hover drifts out of step with the server in both directions. |
| The old enriched fertilizer recipe shows up in NEI. | It still crafts in the machine; NEI does not list it. |
| Lapis Caelestis breaks at the harvest-speed rate with a pickaxe. | The slower bare-hand rate, though the hammer fix works either way. |

Every row is about what you see or feel on your own machine.

## Nothing new in the world

No blocks, no items, no new recipes beyond the fertilizer one the server also has, and no packets or network channel. There is no second config file and no extra key beyond the shared `config/patchee.cfg`.

The server jar does the real work. When the two disagree, the server is right, and all the client copy does is stop your screen lagging behind it.

## Settings that disagree

The tank clear is decided on the server from your handshake, not from your client's config. If you turn `enableSuperTankFix` off on your client alone, the server still clears the effects for you, so you may see nothing while your own setting says otherwise. Turn it off on both, or leave it on.

The pollution numbers are not negotiable. Patchee never changes what the server sends, so hiding the visuals only helps players who install the jar themselves.

## Install and remove

Close Minecraft. Open your own instance's `mods` folder, which is not the server's folder. Put the same `patchee-<version>.jar` in, unzipped, and start the game. Use the same jar as the server so the two halves agree.

To remove it, delete the jar and start the game. The GregTech client config keeps the two pollution flags Patchee wrote, with a timestamped `.bak` beside it, so smog stays off until you change them back. Nothing else is left behind: no world data, no registered block or item, and the server keeps working as before.
