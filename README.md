# ESC Only — Fabric 26.3

Client-side Fabric mod. While an `AbstractContainerScreen` is open, the E key is consumed and does not close the screen. ESC is left untouched and continues to close the screen normally.

## Scope
- Vanilla handled screens: crafting table, furnace, chest, anvil, etc.
- Modded container screens that extend `AbstractContainerScreen`.
- The normal player inventory screen (`InventoryScreen`) is explicitly excluded, so its E-key behavior stays vanilla.

## Build
Requirements:
- JDK 25
- Gradle (or add a Gradle wrapper)
- Internet access for the first Gradle dependency download

Run:
```bash
gradle build
```

The jar will be created in:
`build/libs/esc-only-1.0.0.jar`

Copy that jar into the instance's `mods` folder.

## Important testing note
This is a first source build, not a game-tested binary. Build it and test in a copied instance/world first. If your launcher reports a Mixin target or method-signature error, send `latestlog.txt`; mappings and GUI internals can change between Minecraft builds.

## Version basis
The project is configured for Minecraft 26.3, Fabric Loader 0.20.1 and Java 25, following the Fabric 26.3 example project configuration.
