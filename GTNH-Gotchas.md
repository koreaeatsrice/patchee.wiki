# GTNH Gotchas

Most of what follows comes from how 1.7.10 loads classes and how it names members: a class loads before any config exists, and the same class carries different member names in dev and in production.

| Setting | Value | Where |
|---|---|---|
| Minecraft | 1.7.10 | `gradle.properties` (`minecraftVersion`) |
| Forge | 10.13.4.1614 | `gradle.properties` (`forgeVersion`) |
| MCP channel | `stable` | `gradle.properties` (`channel`) |
| MCP mappings | `12` | `gradle.properties` (`mappingsVersion`) |
| Java syntax | Jabel (`enableModernJavaSyntax = jabel`) | `gradle.properties` |
| Coremod class | `asm.FMLPlugin` | `gradle.properties` (`coreModClass`) |
| Mixins | Off (`usesMixins = false`) | `gradle.properties` |

Patchee does not use Mixins. Its class changes are plain `IClassTransformer`s registered by `FMLPlugin`, and adding a Mixin would change the build's contract.

## MCP names and SRG names

A dev environment such as `./gradlew runServer` uses MCP names, so you see `World.setBlock`. A production jar runs against obfuscated Minecraft and calls SRG names, `func_12345_a` and `field_12345_a`, and the mods on a real server carry those. Class names stay readable in both, because FML remaps them; members are the part that differs.

So do not match on a Minecraft member name. Match the instruction shape, the opcodes, the descriptors of the mod's own methods, or a constant. A mod's own class and member names are stable and can be named in code: `serverutils.data.ServerUtilitiesTeamData`, `ic2.core.item.armor.ItemArmorQuantumSuit`, `gravisuite.ItemAdvancedJetPack`. `javap -c` prints SRG names for a production jar and MCP names for a dev jar, which is expected rather than a wrong class.

## Client-only classes do not exist on a server

A `@SideOnly(Side.CLIENT)` class is absent on a dedicated server. Calling one, or resolving a method whose signature mentions one, throws `NoClassDefFoundError`. `SelfTest` records a live case: resolving `ItemBarrelMover.isTEMovable` pulled in `IIconRegister` and died, so the check now runs JABBA's own gate loop. Any transformer or reflection helper that touches a client-only signature needs a side guard.

## Load order

FML discovers coremods before it builds mods. Each coremod's `IFMLLoadingPlugin` is constructed and `injectData` runs before mod construction, then the transformers fire as classes load, not at a lifecycle event. After that come `preInit`, `postInit` and server start.

The order between two coremods is not a contract. GregTech reads `config/GregTech/Pollution.cfg` in its own coremod's static initialiser, and FML runs that before Patchee's `injectData`, so the rewrite lands after the read and takes effect on the next boot. The in-memory pass at `postInit` fixes the current one, and there is no earlier hook to move the write up to.

If your feature writes a file another mod reads in its `preInit`, you need `early()` and a `before:<modid>` dependency, the way VeinConfig does. Two jars with the same modid abort the boot with a duplicate mod error.

## FML throws the client's mod list away

The handshake carries the joining client's mod list once, in the HELLO state's `accept`, and FML keeps no copy, so the answer has to be recorded while the list is in hand. Patchee keeps one boolean per connection and lets it die with the connection.

Every `FMLHandshakeServerState$N` has an `accept` with the same descriptor, so the descriptor alone cannot identify the right one. Only HELLO references `FMLHandshakeMessage$ModList` and `ClientHello`, and `HandshakeModListPatchTest` asserts exactly that.

## A transformer can read neither Configuration nor Toggles

Forge's `Configuration` does not exist at class load, and `Toggles` is built in `preInit`. So each patch that needs a switch parses `config/patchee.cfg` itself, and a transformer that needs a value the feature publishes later uses a static holder that the arm step overwrites.

## Reflection or ASM

| You need to change | Use | Why |
|---|---|---|
| A static field's value (list, array, boolean) | Reflection | Reachable at runtime, no bytecode edit. |
| A registry entry, a recipe, a config file | The mod's API, a Forge registry, or a file write | No bytecode involved. |
| A reaction to an event | `@SubscribeEvent` on the right bus | No bytecode involved. |
| A constant, a return value or a constructor argument inside a method | ASM | None of the three is a field. |
| A branch that does not exist | ASM | Reflection cannot add control flow. |

Reflection is preferred: it stays readable, a test can call it, and a failure names the member. ASM is the exception, used only when the thing to change has no runtime representation.

Using it costs something. A wrong stack map frame makes the JVM reject the class at load, so Patchee changes operands where it can and leaves frames alone where it injects. A new mod build changes the bytecode and the matcher stops firing silently, so every transformer reports a site count. The loader can transform a class more than once, so every patch detects its own output. And a transformer sees every class, so the name gate comes first and a non-target class has to come back byte-identical.

## Event buses

Forge's bus, `MinecraftForge.EVENT_BUS`, carries `PlayerEvent.BreakSpeed` and the block events. FML's bus carries lifecycle and tick events, and a handler on the wrong one never runs. `FMLServerStartedEvent` also fires while the universe is still loading for some mods, so the self-test waits for the first server tick.
