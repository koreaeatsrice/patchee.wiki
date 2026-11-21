# GTNH gotchas

For an implementer who is new to 1.7.10. The full page is
[GTNH-INTERNALS.md](https://github.com/koreaeatsrice/patchee/blob/main/docs/ops/GTNH-INTERNALS.md).

## The toolchain

Minecraft 1.7.10, Forge 10.13.4.1614, MCP `stable` mappings `12`, Jabel syntax, no Mixins.

## Two sets of names

At runtime, Minecraft's **members** have two names:

- **SRG** in production: `func_12345_a`, `field_12345_a`. A released mod jar calls these.
- **MCP** in dev: `setBlock`, `getCommandSenderName`. `./gradlew runServer` uses these.

Class names are readable in both: FML remaps them, which is why a crash report shows
`net.minecraft.world.World.func_72914_a`.

What this means:

- Do not match on a Minecraft member name; it differs by environment.
- A mod's own class and member names are stable and can be named in code.
- Verify anything you are unsure of with `javap` on the jar the pack ships.

## Load order

1. FML discovers coremods before mods.
2. `injectData` runs during loading.
3. Transformers fire when a class loads.
4. Every mod's `preInit`, then every mod's `postInit`, then server start.

The order between two coremods is not a contract. That is why the pollution config write takes effect on the next
boot and the in-memory pass fixes the current one.

Two jars with the same `modid` abort the boot. No "last one wins".

## Reflection or ASM

| Change | Use |
|---|---|
| A static field value | Reflection |
| A registry entry, recipe, config file | The mod's API or a file write |
| An event reaction | `@SubscribeEvent` |
| A constant, a return value, a constructor argument | ASM |
| A branch that does not exist | ASM |

## Why the sides disagree

The client accumulates break progress and sends the dig packet at `1.0F`; the server only validates a `0.7F`
minimum. A server-only floor changes nothing a player feels. That is why the break-speed features apply on both
sides.

`@SideOnly(Side.CLIENT)` classes do not exist on a dedicated server. Touching one throws `NoClassDefFoundError`.
Guard it.

## Inspecting a jar

```sh
unzip -l Mod.jar | grep -i ClassName
javap -p -classpath Mod.jar package.ClassName
javap -p -c -classpath Mod.jar package.ClassName
javap -p -s -classpath Mod.jar package.ClassName
```

`javap -c` shows SRG names for a production jar and MCP names for a dev jar. That is expected.

## See also

- [Bytecode transformers](Bytecode-Transformers) — the patch contract.
- [Licences and clean room](Licences-And-Clean-Room) — copying rules.
- [Testing](Testing) — the real-jar layers.
