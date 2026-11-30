# Client And Server Sides

Patchee goes on the server, and a player joins with a stock client. Every side question follows from that.

## No packet, no channel

Patchee registers nothing with `NetworkRegistry` and defines no `IMessage` or `IPacket`. The maintained check is:

```sh
grep -rn "SimpleNetworkWrapper\|NetworkRegistry\|IMessage\|IPacket" src/main/java
```

It has to print nothing. The word `network` does appear, in FML's own handshake classes the tank patch reads and in a comment naming IC2's own packet; neither is a channel Patchee registers. If a feature seems to need one, the design is wrong: either the server can do it alone, or it is a client-side cosmetic that needs no server data.

## The handshake hook

One fix has to know whether the player's client runs Patchee: the tank effect clear. FML sends the client's mod list once during the handshake and keeps no copy, so `HandshakeModListTransformer` inserts one call at the entry of FML's own server-side HELLO handler and records one boolean per connection.

That is not a packet and not a client requirement. The list it reads is one the stock handshake already sends, and the hook opens no channel. A client without Patchee is recorded as absent, and an unseen connection also answers absent, so the clear never runs for it.

## Which side runs what

| Shape | Contract | Features |
|---|---|---|
| Server-only | The server changes behaviour and a stock client needs nothing. | Dolly, GlassBreak, VeinConfig, TeamChunkCap, GT++ fish trap, the Fish Trap move keys |
| Both sides, client optional | The server half is complete. A client copy only improves what that player sees or feels, and a stock client is never left worse off. | Twilight Forest break floors, mattock speed, the tank clear, the fertilizer NEI refresh, IC2 and GraviSuite flight, pollution visuals, Lapis Caelestis |
| Client-only | Cosmetic and inert without Patchee. The server is not involved. | NEI's F7 overlay |

Take the first shape that works. The second is for making a server fix feel right to players who also installed the jar, not for making it function.

## The proxy

`CommonProxy` builds one feature set on both sides and branches in three places: the early pipeline runs only on `Side.SERVER` with the master switch on, `postInit` returns after one line when the master switch is off, and `serverStarted` schedules the self-test when `runSelfTest` is on. `ClientProxy` is eight lines and overrides nothing, so a client and a server read the same keys and print the same banner.

## Why some changes need both sides

1.7.10 is not server-authoritative for everything. The client adds up break progress in `PlayerControllerMP` and sends the dig packet at `1.0F`, while the server only checks for a `0.7F` minimum, so a speed floor applied only on the server changes nothing a player feels. `AuroraBreak`, `ArcticFurBreak` and `FinalCastleBreak` therefore apply it on both sides: a stock client keeps the stock speed, and the server half stops the server refusing the faster break.

IC2 and GraviSuite send their own key-state packets, so a patched server and an unpatched client disagree in both directions rather than only on the climb. The same jar on both sides is the fix, and a stock client is still playable.

## The event guard

Any handler that touches server state opens with `if (event.world == null || event.world.isRemote) return;`. A handler that runs on the client must not mutate state the server owns.

## What breaks client optionality

Any of these breaks it: a packet or channel, a hard client-mod dependency, an unguarded client-only class, a changed block or item registration set, world data a stock client has to interpret, or a one-sided class patch with no name gate or side guard. All of them are out of scope even when they work on a patched client, and a pull request that makes the jar required gets rejected.
