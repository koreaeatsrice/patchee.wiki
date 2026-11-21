# Client and server sides

For an implementer deciding which side a feature runs on. The product rule is [Client Is Optional](Client-Is-Optional);
this page is the mechanics.

## No packet

Patchee registers no network channel and defines no packet. The check must stay empty:

```sh
grep -rn "SimpleNetworkWrapper\|NetworkRegistry\|IMessage\|IPacket" src/main/java
```

If a feature seems to need a packet, the design is wrong: either the server can do it alone, or it is a
client-only cosmetic.

## Gate the step

A server-only step checks the side and skips with a line:

```java
if (FMLCommonHandler.instance().getSide() != Side.SERVER) {
    return Outcome.SKIPPED;
}
```

Real cases are `GlassBreakFeature` and `TeamChunkCapFeature`. A client-only step checks `!= Side.CLIENT`
(`LightOverlayFeature`, `PollutionVisualsFeature`).

## Guard the event

An event handler checks before touching server state:

```java
if (event.world == null || event.world.isRemote) return;
```

`GlassBreakFeature` does this; `GlacierGate` also checks `!player.worldObj.isRemote` before reading progression.

## Why both sides are sometimes needed

1.7.10 is not server-authoritative for breaking blocks. The client accumulates break progress and sends the dig
packet at `1.0F`; the server only validates a `0.7F` minimum. A floor applied only on the server changes nothing a
player feels. The Twilight Forest break features therefore apply it on both sides. A stock client keeps the stock
speed; the server half stops the server refusing the faster break.

The IC2 and GraviSuite flight edits are the second case: those mods send their own key state, so a patched server
and an unpatched client can disagree in both directions. The same jar on both sides is the fix, and a stock client
is still playable.

## How it is proven

- The server side: the CI smoke job boots a real server with `runSelfTest=true` and fails on a missing arm line or
  any `[SelfTest] FAIL`.
- A client-only claim: the class is client-only and the feature has a side guard. A dedicated server never loads
  the NEI renderer, so the transformer never fires.
- The stock-client join: a real client with no Patchee, clean logs on both sides. There is no automated substitute.

## What breaks it

- a packet, a channel or a `NetworkRegistry` handler;
- a hard client-mod dependency, or an unguarded client-only class;
- a changed block or item registration set;
- world data a stock client must interpret;
- a one-sided class patch with no name gate or side guard;
- an event handler that mutates server state from the client.

## See also

- [Client Is Optional](Client-Is-Optional) — what a player gets.
- [Bytecode transformers](Bytecode-Transformers) — the class patches.
- [How the pipeline works](How-The-Pipeline-Works) — where a step runs.
