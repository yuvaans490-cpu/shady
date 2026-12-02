# Shader Worker (Fabric, Minecraft Java 1.21.11, client only)

Applies a low shader/GPU cost graphics profile at game start: FAST graphics (no Fabulous
transparency shader), no entity shadows, no clouds, minimal particles, low biome blend,
shorter entity distance. Edit `.minecraft/config/shaderworker.json` to change any of it,
or set `"enabled": false` to turn the mod off.

## Build the jar
Option A (local): install JDK 21 + Gradle 9.9.3 (9.2.1 if Loom reports a compatibility error), then in this folder run `gradle build`.
The jar is `build/libs/shaderworker-1.0.0.jar`.

Option B (no install): push this folder to a GitHub repo, open the Actions tab, and
download the `shaderworker-jar` artifact.

## Install
1. Install Fabric Loader 0.18.4+ for Minecraft 1.21.11 (fabricmc.net/use/installer).
2. Put these in `.minecraft/mods`: `shaderworker-1.0.0.jar`, Fabric API (required),
   and optionally Mod Menu.
3. Launch the Fabric 1.21.11 profile. Check the log for "Shader Worker applied".
