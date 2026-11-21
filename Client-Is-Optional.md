# Client Is Optional

For a player or owner deciding whether to put Patchee on a client.

Deeper: [docs/guide/CLIENT.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/guide/CLIENT.md).

## The rule

Patchee is installed on the server. A player joins with a stock client and nothing installed. That is the normal case, not a workaround.

A pull request that makes the jar required on the client is rejected by policy. It is not offered as an option, and it is not a "premium" or "full" mode. The mod cannot add a network channel or a packet. A build that needs the client breaks the whole design.

The client copy exists for one reason: to make your own screen match the server.

A client copy cannot change a server rule. The server decides what the server does; the client copy only decides what you see. A switch you turn off on your machine does not turn it off on the server, and the other way round.

## What a client copy adds

| On your screen | With Patchee on the client | With a stock client |
|---|---|---|
| Filled Super Tank or Super Chest | no hunger, slow legs, slow mining or weakness | GregTech's own four effects while you carry it, fading on GregTech's timer after you put it down, up to ten minutes |
| NEI F7 overlay | marks only pitch-dark blocks | marks NEI's fixed light levels, more blocks than can spawn |
| Sand and snow with the mattock | shovel speed | old slow speed |
| Twilight Forest break speed | 10 tick floor on aurora, deadrock and castle blocks | plain 1.7.10 speed, no mismatch |
| GregTech smog, fog, particles and tints | not drawn | drawn when pollution is high enough |
| Fish Trap output sorting | middle-click sorts the 18 output slots | plain shift-click still works |
| IC2 and GraviSuite hover | rise and sink match the server | your hover drifts out of step with the server |
| Enriched fertilizer recipe | shows up in NEI | works in the machine, no NEI entry |

None of that changes the world. Each row is about what you see or feel on your own machine.

## What it does not add

A client copy adds no blocks, no items and no recipes. It adds no packets and no network channel. It adds no extra config file and no new key beyond the shared `config/patchee.cfg`.

The server jar does the real work. When the two disagree, the server is right. All a client copy does is stop your screen from lagging behind it.

## The pollution caveat

The server always sends every client GregTech's real pollution number. Patchee never changes that packet, in any setting.

So a client without Patchee still draws GregTech's own smog when pollution is high enough. The number really is sent to it. Hiding the visuals only helps players who install the jar themselves.

The tank effects are the other way round. A stock client is never cleared: it keeps GregTech's own debuff and GregTech's own timer, so nothing is stuck and nothing is out of step. Only a client whose handshake tells the server it runs Patchee has its effects cleared.

## How to install on a client

1. Close Minecraft.
2. Open your own instance's `mods` folder. This is not the server's folder.
3. Put the same `patchee-<version>.jar` in. Do not unzip it.
4. Start the game.

That is all. There is nothing to configure. Use the same jar as the server, so both halves agree.

## How to remove it

Delete the jar from your `mods` folder. Start the game.

There are no leftovers. No world data is written, no item is added, and the server keeps working exactly as before. You go back to the stock client behaviour in the table above. Nothing in `config/patchee.cfg` matters on your machine once the jar is gone.

## Say it plainly

Patchee is never required on the client. If a player asks whether they must install it to join, the answer is no.

## See also
[[Client-And-Server-Sides]] · [[Feature-List]]
