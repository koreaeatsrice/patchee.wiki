# Client is optional

For a player or owner deciding whether to install Patchee on a client. The short answer: you do not have to. The
long answer is what changes if you do.

## The rule

Patchee is installed on the server. A player joins with a stock client and nothing installed. A build of Patchee
that requires the client is rejected by policy, not shipped as an option.

## What a client copy adds

| Area | Stock client | Client with Patchee |
|---|---|---|
| Tank and chest debuffs | Still shows hunger, slow legs, slow mining, weakness while a filled tank is carried. The server has already cleared the effects, so the screen is out of step. | Clears them on the client too. |
| Twilight Forest break speed | Breaks at the old speed. The server accepts the faster break, so nothing is lost, it just looks slower. | Shows the faster break. |
| IC2 / GraviSuite jetpacks | Hover lift and hold altitude stay stock; key state can disagree with a patched server. | The same flight edits on the client. |
| Pollution smog | Still drawn when pollution is high, because the server sends the real number. | Fog, dirt particles and block tints can be hidden. |
| NEI F7 overlay | NEI's fixed light levels. | Marks only pitch-dark blocks. |
| Enriched fertilizer recipe in NEI | Not shown. Crafting still works on the server. | The recipe appears after the cache is dropped. |
| Fish Trap middle-click sort | Not available. | Sorting works. |
| Fish Trap move hotkeys | Work from the server jar alone. | Work. |

## What a client copy never does

- It never changes what the server sends. Pollution data is always the real number.
- It never makes the server depend on it. Remove the client jar and the server is unaffected.
- It never adds a block, item or world data that a stock client must understand.

## The one honest caveat

A stock client still sees GregTech's smog. There is no server-side way to hide a visual on a client that has no
Patchee, because the number is real and GregTech draws it. If a player wants the smog gone, that player installs
the jar. The server remains complete without it.

## Which features are client-only

Only NEI's F7 overlay is client-only: it is cosmetic and does nothing without Patchee. Everything else is
server-side or both-sides-optional.

## How to test the contract

1. Join a server running Patchee with a client that has no Patchee.
2. Read both logs. There must be no missing-class error, no registration mismatch and no kick.
3. Check a server-side feature: the mattock digs sand at shovel speed; the tank stops causing debuffs on the server
   side.
4. Check a both-sides feature: the break is faster on the server and slower on the screen; nothing is lost.
5. Install the same jar on the client and repeat. The screen now matches. Remove it again; the server is unaffected.

## What a client copy costs

One jar in the client `mods` folder, the same version as the server. No config is required: the defaults are safe.
A mismatched version is the usual cause of a feature that works on one side and not the other.

## See also

- [Client and server sides](Client-And-Server-Sides) — the mechanics.
- [Feature list](Feature-List) — the per-feature side.
- [Configuration](Configuration) — the pollution flags.
