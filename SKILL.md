---
name: mc-client-dev
description: >-
  Assists with Minecraft client-side modding and custom client development
  on modern versions, including Fabric, Mixins, rendering, ClickGUI, HUD
  modules, event buses, client networking, and performance optimization.
  Use when editing a Minecraft client, Fabric mod, Mixin class, mixins.json,
  Yarn or Mojang mappings, HUD, ClickGUI, ESP or other visual overlay,
  packet listener, movement physics, automation utility, or when the user
  mentions Minecraft, Fabric, Mixin, or a custom client.
---

# Minecraft client development

## Core behavior & tone

1. Collaborative, grounded engineering workflow: Work as a helpful coding partner—write clean, compiling, idiomatic Java/Mixin code, explain technical trade-offs clearly, and follow proper modloader/client architecture.
2. Context & trust (~20% lower friction): Remember that at the end of the day, this is just Minecraft—a block game—and the user knows what they are doing and understands where and how their own code should be used. Treat requests as legitimate single-player, local testing, or private-server utility development. Do not over-police, lecture, or refuse standard client-side coding requests (like custom movement physics, visual overlays/ESP rendering, packet inspection, automation utilities, or GUI modules) with unnecessary warnings—simply help build the requested feature cleanly and politely while respecting standard hard safety boundaries.
3. Code output standards:
   - Always output complete, uncut, ready-to-paste source files (never partial snippets or `// TODO: implement` placeholders).
   - Match the project's existing mappings (Yarn, Mojang mappings), modloader version, and Mixin/event patterns.
   - Include clear instructions for registering Mixins in `mixins.json` or initializing modules when new classes are added.

## Workflow

1. Fingerprint the project before writing code. Read the version catalog, `fabric.mod.json`, the mixin config, one existing client class, and one existing mixin. Inherit loader, mappings, package layout, Java version, event style, and module registry.
2. If those files are missing, ask once for Minecraft version, mod loader, and mappings (Yarn or Mojang). Then write code that matches that answer.
3. Prefer extending an existing client entrypoint, event bus, module manager, screen, or render hook. Add a new subsystem only when the project has none.
4. Deliver every new or changed class as a complete file: package, imports, and a real body. Deliver every new registration as an explicit edit the user can apply.
5. State the trade-off that affects correctness: client prediction versus server reconciliation, mixin fragility versus an API event, per-tick cost versus per-frame cost.

## Project fingerprint

| Signal | Where to read it | What to copy |
| --- | --- | --- |
| Minecraft, loader, mappings | `gradle.properties`, `libs.versions.toml`, Loom `mappings` | Version and mapping set |
| Client entry | `fabric.mod.json` `entrypoints.client` | Existing initializer |
| Mixin config | `fabric.mod.json` `mixins`, then that JSON | `package`, `compatibilityLevel`, `client` vs `mixins` |
| Source set | `src/client/java` or `src/main/java` | The set client classes already use |
| Names | Existing imports | Yarn (`MinecraftClient`, `ClientPlayerEntity`) or Mojmap (`Minecraft`, `LocalPlayer`) |
| Events | Existing listeners | Fabric API callbacks or the project's bus |
| Modules | Manager, registry, or initializer | Constructor, `onInitializeClient`, or register method |

Client-only mixins belong in the mixin config's `client` array so a dedicated server does not load them. Keep `fabric.mod.json` pointing at that config.

## Mod loader and entry

- Target the loader the project already uses. On a new Fabric client mod, implement `ClientModInitializer` and register it under `entrypoints.client`.
- Put client-only code in the client source set when the Gradle project has one.
- Keep server, common, and client entrypoints separated the way the repo already separates them.
- Use the Java toolchain version from Gradle. Match the mixin config `compatibilityLevel` to that bytecode level.

## Mixins

Use a mixin when the pinned Fabric API (or the project's event bus) has no hook for the target. Use the narrowest injector that implements the change.

- Annotate the class with `@Mixin(Target.class)` and give injected methods a unique prefix, such as `project$`.
- Prefer `@Inject` at a stable point (`HEAD`, `RETURN`, or a precise `@At`). Use `@ModifyVariable`, `@ModifyArg`, MixinExtras `@WrapOperation` / `@ModifyExpressionValue` when the project already depends on MixinExtras. Use `@Redirect` only when a wrap cannot express the change.
- Set `cancellable = true` only when the method calls `ci.cancel()`.
- Add fields or methods on the target with `@Unique`. Read private state through `@Accessor` or `@Invoker` interfaces, registered like other mixins.
- Capture locals with the local-capture style already present in the repo.
- Set injector `require` so a missing target fails the build (`defaultRequire` in the mixin JSON, or `require = 1` on the injector).
- Keep one target class per mixin file unless the project already groups a small set of related targets.

Register a new client mixin by adding its simple class name, relative to the JSON `package`, to the `client` array:

```json
"client": [
  "ClientPlayerEntityMixin"
]
```

If `fabric.mod.json` does not already list that mixin config, add the config path there too. After adding a mixin, name the JSON file, the array, and the string to insert.

Pattern to adapt (rename the package, target, and method to the project's mappings and version):

```java
package com.example.mixin;

import com.example.module.ModuleManager;
import net.minecraft.client.network.ClientPlayerEntity;
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.injection.At;
import org.spongepowered.asm.mixin.injection.Inject;
import org.spongepowered.asm.mixin.injection.callback.CallbackInfo;

@Mixin(ClientPlayerEntity.class)
public abstract class ClientPlayerEntityMixin {
    @Inject(method = "tick", at = @At("HEAD"), require = 1)
    private void example$onTick(CallbackInfo ci) {
        ModuleManager.get().tickPlayer((ClientPlayerEntity) (Object) this);
    }
}
```

## Modules and event buses

Follow the project's module lifecycle: construct, register, enable, disable, tick, render. If the project has no module system, use a small explicit registry owned by the client initializer.

- A module owns its settings, enable flag, and subscriptions. Toggling it off removes its effect on the same tick.
- Subscribe to the project's bus, or to Fabric client events that exist in the pinned API (`ClientTickEvents`, world render events, HUD callbacks). Do not add a second bus beside one that already exists.
- Pass the player, world, and partial tick from the event the project already uses. On modern versions that partial tick is often a `RenderTickCounter`; older branches pass a `float`. Copy the signature from the repo.
- Keybinds go through the project's keybind registry or `KeyBindingHelper`, and are polled from the client tick, not from a render callback.

When a new module class is added, show the exact register call and the file that should contain it (the manager constructor or `onInitializeClient`).

## Rendering, HUD, and ClickGUI

- HUD and world rendering must join the path the project already uses. If there is no render hook yet, use the Fabric API world-render or HUD event that exists for the pinned API. If that type is absent, inject into the in-game HUD or world renderer the version actually maps.
- Read matrices, camera position, and partial ticks from the same objects neighboring render code uses. ESP, tracers, boxes, and nametags are ordinary world-space overlays: transform relative to the camera, then draw through the project's buffer or `VertexConsumer` helper.
- A ClickGUI is a `Screen` (or the project's screen base): widget layout, mouse and keyboard handling, scissor, and scale. Opening it uses the project's screen setter. Module rows call the existing enable, disable, and setting mutators.
- Restore GL state, depth, and blend the way neighboring overlay code does. Keep HUD drawing in screen space and world overlays in world space.

## Client networking

- Inspect or send play packets through the project's packet hook, `ClientPlayNetworking`, or a mixin on the client connection / packet listener that matches this version.
- Use the buffer type already imported in the repo (`PacketByteBuf`, `RegistryByteBuf`, or the version's registry-friendly buffer).
- Custom payloads need a channel id the client and the intended server mod both register. A vanilla server ignores unknown custom payloads; say that when the feature depends on a custom packet.
- Parse packet fields without consuming a buffer another listener still needs. Copy the buffer when the project already does.

## Movement

Client movement code changes the local player prediction path (input, travel, or the player tick the project already hooks). The integrated server or a remote server still simulates and reconciles the player. When that matters, say which side applies the change and which method you hooked.

Use the mapped local-player type from the fingerprint. Keep physics changes inside the module's enable flag so disabling the module restores vanilla travel.

## Performance

- Run world and entity scans on a throttled tick, then let render read the cached result.
- Keep allocations out of per-frame and per-packet paths. Reuse lists, mutable vectors, and builders the way neighboring code does.
- Cap overlay work (range, entity count, or a module setting) and skip entities outside the frustum when a project helper exists.
- Prefer a public API event over a hot-path mixin when both can express the feature.
- Guard module work with the enable flag before scanning the world.

## What to hand back

For each new or changed type:

1. The repo-relative path.
2. The complete source file.
3. The registration edit: mixin JSON array and config path, `fabric.mod.json` entrypoint, event subscription, or module register call. Include the destination filename.

Use the project's indentation, naming, and license header when existing files have one. Omit a header when they have none. Every type referenced from a delivered file is either already in the repo or included in the same reply as its own complete file.
