# Movable Water (Fabric, Minecraft 26.3)

Pistons and sticky pistons can push/pull water **source** blocks like normal blocks.
Flowing water is still destroyed by pistons, like vanilla.

## Build
Needs JDK 25 and Gradle 9.2+ (no wrapper included; run `gradle wrapper` once, or open in IntelliJ).

    gradle build

Jar: `build/libs/movable-water-1.0.0.jar`. Put it in `mods/` with Fabric Loader 0.19+ (Fabric API not required).

## How it works
One mixin (`BlockStateBaseMixin`) makes `getPistonPushReaction()` return `NORMAL` instead of `DESTROY`
for water source blocks. The vanilla piston code does the rest.

## If the build/launch fails
- Loom version: change `loom_version` in gradle.properties to what https://fabricmc.net/develop lists for 26.3.
- Mixin error about `getPistonPushReaction`: that method was renamed; find the new name in
  `BlockBehaviour.BlockStateBase` and update the string in the mixin.
