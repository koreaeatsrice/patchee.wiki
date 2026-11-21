# Client and server sides

For an implementer who has to decide which side a piece of code runs on.

Deeper: [docs/internals/SIDES.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/internals/SIDES.md).

Patchee goes on the server. A player joins with a stock client and nothing installed. That is the whole
design constraint. Every side decision follows from it.

## No packet, ever

Patchee registers no network channel and defines no packet. The check must print nothing:

```sh
grep -rn "SimpleNetworkWrapper\|NetworkRegistry\|IMessage\|IPacket" src/main/java
```

Today it prints nothing, and it must stay that way. A comment that mentions IC2's own packet is the
only place the word network appears.

If a feature seems to need a packet, the design is wrong. Either the server can do it alone, or it is a
client-only cosmetic that needs no server data.

## The handshake hook

One fix has to know whether the player's client runs Patchee: the tank debuff clear. FML sends the
client's mod list once, during the handshake, and keeps no copy afterwards. So
`HandshakeModListTransformer` adds one call at the entry of FML's own server-side HELLO handler and
records one boolean per connection.

That is not a packet and not a client requirement. The list it reads is one the stock handshake already
sends, and the hook opens no channel. The class FML uses here is its server-side one, so on a dedicated
server no client half ever runs it and nothing is asked of a stock client. A client without Patchee is
recorded as absent, and an unseen connection also answers absent, so the clear never runs for it.

## The three shapes

| Shape | Contract | Features |
|---|---|---|
| SERVER-ONLY | The server changes behaviour. A stock client needs nothing. | Dolly, GlassBreak, VeinConfig, TeamChunkCap, Fish Trap hotkeys |
| BOTH-SIDES-OPTIONAL | The server half is complete. A client copy only improves what that player sees or feels. | Twilight Forest break-speed floors, mattock shovel speed, Super Tank effect clear (server clears only for a client whose handshake listed Patchee), fertilizer NEI refresh, IC2 and GraviSuite flight edits, pollution visuals |
| CLIENT-ONLY | Cosmetic, and inert without Patchee. The server is not involved. | NEI's F7 light overlay |

Pick the first shape that works. "Both sides" is not how you make a server feature work. It is how you
make a server feature feel better for players who also installed the jar.

## How the proxy gates by side

`CommonProxy` builds one feature set on both sides, then branches at three points:

| Point | Condition | Line |
|---|---|---|
| Early pipeline | `getSide() == Side.SERVER && toggles.masterEnabled()` | `CommonProxy.java:66-69` |
| `postInit` master gate | Master switch off means one INFO line and return | `CommonProxy.java:72-78` |
| `serverStarted` | VeinConfig verify under the same server condition; `SelfTest.schedule` when the master switch and `runSelfTest` are on | `CommonProxy.java:80-94` |

`ClientProxy` is eight lines and overrides nothing. Its comment says any future client override must call
`super`. So the registry, the config and the banner are identical on both sides, and a client and a
server read the same keys.

## Worked example: GlassBreakFeature

The feature arms on the server only. On a client it says so and stops:

```java
if (FMLCommonHandler.instance().getSide() != Side.SERVER) {
    // "[GlassBreak] client - Blood Arsenal's glass-cut debuffs are applied on the server; nothing to do here"
    return Outcome.SKIPPED;
}
```

`GlassBreakFeature.java:126`. Then:

- it finds Blood Arsenal's bleeding potion by reflection, from the first class in
  `GlassBreak.POTION_OWNER_CLASSES` that exists. A missing owner class is a hard `FAILED`, not a skip,
  because without a potion id there is nothing to remove;
- it publishes `GlassBreak.configure(...)` and registers its handler;
- the handler runs at `EventPriority.LOWEST`, so it runs after Blood Arsenal's own `NORMAL` handler in
  the same dispatch, and long before any tick;
- the handler guards first: `if (event.world == null || event.world.isRemote) return;`
  (`GlassBreakFeature.java:219`). Then it checks the block, the player, and the armour count, and
  removes the bleeding and blindness effects.

The class doc says it plainly: the potions are applied on the server, so clearing them there is what
reaches the client. The handler catches `Exception | LinkageError` and warns once. A harvest never
breaks over this.

## The pollution rule

Pollution is the model for a client-side improvement:

> **Pollution data is always sent to clients.** Never zero, clamp, delay or rewrite
> `gregtech.api.net.GTPacketPollution`. Every client receives the real number.

The server sends the truth. Only a Patchee client hides the smog, through GregTech's `Pollution Fog` and
`Pollution Dirt` flags in `config/GregTech/Client.cfg` and the in-memory render flags.

So a client without Patchee still draws GregTech's own smog when pollution is high enough. That is
accepted, and it is written down.

A dedicated server does nothing here and logs
`[PollutionVisuals] dedicated server - no client renderer, skipped`.

## Why a change can need both sides

1.7.10 is not server-authoritative for everything. Two cases:

- **Breaking blocks.** The client adds up break progress in `PlayerControllerMP` and sends the dig
  packet at `1.0F`. The server only checks a `0.7F` minimum. A floor applied only on the server changes
  nothing a player feels. So `AuroraBreak`, `ArcticFurBreak` and `FinalCastleBreak` apply it on both
  sides. A stock client keeps the stock speed; the server half stops the server refusing the fast break.
- **Key state.** IC2 and GraviSuite send their own key-state packets. A patched server and an unpatched
  client can disagree in both directions. The same jar on both sides is the fix, and a stock client is
  still playable.

## The event-guard idiom

Any handler that touches server state starts with this line:

```java
if (event.world == null || event.world.isRemote) return;
```

A handler that runs on the client must not change server-owned state.

## What breaks client optionality

Any of these is out of scope, even if it works on a patched client:

- a packet, a channel or a `NetworkRegistry` handler;
- a hard client-mod dependency, or an unguarded client-only class;
- a changed block or item registration set, which changes what a client syncs against;
- world data a stock client has to interpret;
- a one-sided class patch with no name gate or side guard;
- a handler that mutates server state from the client.

A PR that makes the jar required on the client is rejected by policy.

## See also
[[Client-Is-Optional]] · [[How-The-Pipeline-Works]] · [[Bytecode-Transformers]]
