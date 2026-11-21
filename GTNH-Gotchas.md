# GTNH gotchas

For an implementer who is new to 1.7.10.

Deeper: [docs/ops/GTNH-INTERNALS.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/ops/GTNH-INTERNALS.md).

This is not a Forge tutorial. Every item here has bitten this repo or is needed to read its transformers.

## The toolchain

| Setting | Value | Where |
|---|---|---|
| Minecraft | 1.7.10 | `gradle.properties` (`minecraftVersion`) |
| Forge | 10.13.4.1614 | `gradle.properties` (`forgeVersion`) |
| MCP channel | `stable` | `gradle.properties` (`channel`) |
| MCP mappings | `12` | `gradle.properties` (`mappingsVersion`) |
| Java syntax | Jabel (`enableModernJavaSyntax = jabel`) | `gradle.properties` |
| Coremod class | `asm.FMLPlugin` | `gradle.properties` (`coreModClass`) |
| Mixins | Off (`usesMixins = false`) | `gradle.properties` |

Patchee does not use Mixins. The class changes are plain `IClassTransformer`s, registered by `FMLPlugin`. If you add a Mixin, you change the build's contract and the review surface. Do not do it for a small fix.

## Two sets of names

Minecraft's own members have two names at runtime:

| Environment | Names | You see |
|---|---|---|
| Dev, deobfuscated | MCP | `World.setBlock`, `getCommandSenderName` |
| Production, obfuscated | SRG | `func_12345_a`, `field_12345_a` |

`./gradlew runServer` and `./gradlew runClient` run a deobfuscated environment. A released jar runs against obfuscated Minecraft, and the mods on a real server (ServerUtilities, Twilight Forest, IC2) carry SRG members.

Class names are readable in both: FML remaps them, which is why a crash report shows `net.minecraft.world.World.func_72914_a`. Members are the part that differs.

The rule:

- Do not match on a Minecraft member name. Match on the instruction shape, the opcodes, the descriptors of the mod's own methods, or a constant.
- A mod's own class and member names are stable, so they can be named in code: `serverutils.data.ServerUtilitiesTeamData`, `ic2.core.item.armor.ItemArmorQuantumSuit`, `gravisuite.ItemAdvancedJetPack`.
- Reflection on a Minecraft member is environment-dependent. Verify the name in the environment you will run in, and prefer reflecting on the patched mod's own members.

`javap -c` prints SRG names for a production jar and MCP names for a dev jar. That is expected, not a wrong class.

## Client-only classes do not exist on a server

`@SideOnly(Side.CLIENT)` classes are absent on a dedicated server. Calling one, or resolving a method whose signature mentions one, throws `NoClassDefFoundError`.

A live case is recorded in `SelfTest`: resolving `ItemBarrelMover.isTEMovable` pulled in `IIconRegister` and died on a dedicated server. The test now runs JABBA's own gate loop instead.

Any transformer or reflection helper that touches a client-only signature needs a side guard.

## Load order

1. FML discovers coremods before it builds mods. Patchee's coremod comes from the `FMLCorePlugin` manifest attribute, written from `coreModClass = asm.FMLPlugin`.
2. Each coremod's `IFMLLoadingPlugin` is constructed and `injectData` runs, before mod construction.
3. The transformers are installed in the class loader. They run when a class loads, not at a lifecycle event.
4. Every mod's `preInit`, then every mod's `postInit`, then server start.

## The GregTech pollution ordering

The order between two coremods is not a contract.

GregTech reads `config/GregTech/Pollution.cfg` in its own coremod's static initializer. FML runs that initializer before Patchee's `injectData`. So Patchee's file rewrite lands after GregTech has read the file:

- the new values take effect on the next boot;
- the in-memory pass at `postInit` is what fixes the current boot.

Do not "fix" this by moving the write earlier. There is no earlier hook.

A related rule: a mod's own config load can precede yours. If your feature writes a file another mod reads in its `preInit`, you need `early()` and a `before:<modid>` dependency, as VeinConfig does.

## FML throws the client's mod list away

The handshake carries the joining client's mod list once, in the HELLO state's `accept`
(`FMLHandshakeServerState$2`). FML keeps no copy afterwards, so there is no later point to ask. The only
hook is that method, and the answer must be recorded while the list is in hand; Patchee stores one boolean
per connection in a weak map keyed by the Netty `NetworkManager`, so it dies with the connection.

Every `FMLHandshakeServerState$N` has an `accept` with the same descriptor, so the descriptor alone cannot
say which one to patch. Only HELLO references `FMLHandshakeMessage$ModList` and `ClientHello`, and
`HandshakeModListPatchTest` asserts exactly that before trusting the patch.

## A transformer can read neither Configuration nor Toggles

Forge's `Configuration` does not exist when the class loads, and `Toggles` is built in `preInit`. A transformer can use neither.

That is why `LightOverlaySettings`, `TeamChunkCapSettings`, `ChestplateFlightSettings` and `FinalCastleBreakSettings` parse `config/patchee.cfg` themselves. A transformer may also use a static holder that the feature republishes later, as TeamChunkCap does.

## Reflection or ASM

| You need to change | Use | Why |
|---|---|---|
| A static field's value (list, array, boolean) | Reflection | Reachable at runtime; no bytecode edit. |
| A registry entry, a recipe, a config file | The mod's API, a Forge registry, or a file write | No bytecode involved. |
| A reaction to an event | `@SubscribeEvent` on the right bus | No bytecode involved. |
| A constant inside a method | ASM | A constant is an operand, not a field. |
| A return value inside a method | ASM | There is no hook. |
| A constructor argument inside a method | ASM | Same. |
| A branch that does not exist | ASM | Reflection cannot add control flow. |

Reflection is preferred. It is readable, testable, and fails with a named exception. ASM is the exception, used only when the thing to change has no runtime representation.

## What ASM costs

- Verification. A wrong stack map frame or a bad local variable index makes the JVM reject the class at load. Patchee changes operands where it can, leaves frames alone where it injects, and leans on the verifier plus a dev server.
- Shape drift. A new mod build changes the bytecode and the matcher stops firing, silently. Every transformer reports its site count, and every matcher tool asserts it.
- Double transforms. The loader can transform a class more than once. Every patch detects its own output and returns the input unchanged.
- Breadth. A transformer sees every class, so the name gate must be the first check. A non-target class must come back byte-identical.

The contract: null in, null out; non-target name, input unchanged; `catch (Throwable)` logs ERROR and returns the original bytes; already-patched input returned unchanged.

## The bus split

| Bus | Carries |
|---|---|
| `MinecraftForge.EVENT_BUS` | `PlayerEvent.BreakSpeed`, block events |
| FML bus | Lifecycle and tick events |

Register on the wrong bus and the handler never runs.

`PlayerEvent.BreakSpeed` can arrive with `y < 0`: Forge Multipart reports its wrapped block at `(0,-1,0)`. Read the block's own hardness in that case, not the world.

## Dev-runtime pins and absences

- Twilight Forest 2.7.41 on the dev runtime; it is the newest build on a resolvable maven, and it applies to `runServer` only.
- Gendustry and MagicBees are absent: jitpack drags an unresolvable CodeChickenLib pin.
- Blood Arsenal is absent, so the smoke job sees the GlassBreak skip line instead of the armed one.

A check or feature that skips because of these is the pin, not a bug.

## Verify names, never guess

Guessing a class, field or method name is forbidden. Inspect the jar the pack actually ships:

```sh
unzip -l ServerUtilities-2.4.9.jar | grep -i 'TeamData\|ClaimedChunks'
javap -p -classpath ServerUtilities-2.4.9.jar serverutils.data.ServerUtilitiesTeamData
javap -p -c -classpath ServerUtilities-2.4.9.jar serverutils.data.ServerUtilitiesTeamData
javap -p -s -classpath ServerUtilities-2.4.9.jar serverutils.data.ServerUtilitiesTeamData
unzip -p SomeMod.jar path/to/Class.class | strings | grep -i 'something'
```

For real bytes, `tools/matcher-check/` has three tools and three expected results: `MatcherCheck` `RESULT: 8/8 PASS`, `CastleCheck` `RESULT: 10/10 PASS`, `ChestplateCheck` `RESULT: 18/18 PASS`.

## See also
[[Bytecode-Transformers]] · [[Config-And-Toggles]]
