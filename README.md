# Falling Leaves (Unofficial Marrow Port)

Unofficial [Marrow](https://marrowmc.com) port of [Fourmisain/fallingleaves](https://github.com/Fourmisain/fallingleaves) (`v2.0.9`, MIT) written in Blood for standalone vanilla Minecraft `26.4.1`.

> **Disclaimer:** This is an unofficial port. It is not made by, endorsed by, or affiliated with Fourmisain, BrekiTomasson, RandomMcSomethin, or Mojang Studios.

![Falling Leaves on standalone Minecraft 26.4.1](docs/cover.webp)

## Overview

Falling Leaves is a pure client-side (`side: .Client`, zero `CAP_WORLD_WRITE`) mod that works in singleplayer and on unmodified vanilla multiplayer servers. It replaces vanilla ambient falling-leaf particles with configurable, wind-driven leaves, conifer needles, cherry petals, and snowflakes across all 14 Minecraft `26.4.1` leaf blocks (including red, orange, and yellow poplar), modded `#minecraft:leaves`, and custom `leafSpawners`.

- **Requires:** Minecraft `26.4.1` and Marrow `v0.3.8+` (`SDK_SCHEMA_HASH = 0xEFD215AE648041DD`).
- **Parity:** `56 / 56` rows complete against upstream `2.0.9` (`7b629fd58248ba64f52a75be9302de836036fe6d`). See [`PARITY.md`](PARITY.md).

## Features

- **Four particle types and `/particle` support:** `fallingleaves:falling_leaf`, `falling_leaf_conifer`, `falling_cherry`, and `falling_snow`, registered as `BlockParticleOption` types (e.g. `/particle fallingleaves:falling_leaf{block_state:"minecraft:oak_leaves"}`) with random sprites, translucent blending, block tinting, and `registerParticles = false` opt-out for LAN compatibility.
- **Vanilla leaf replacement and `VANILLA` mode:** Suppresses vanilla `FallingParticlesLeavesBlock` emissions strictly during `animateTick` (so `/particle` commands still work) and emits `ParticleImplementation.Vanilla` / `alwaysUseVanillaParticles` particles at your configured spawn rates, including tinted `minecraft:tinted_leaves`.
- **Dynamic resource-pack sprite atlas:** Reads the 9 MIT 5x5 sprites, resource-pack overrides, custom per-block sets (`assets/fallingleaves/particles/block/<ns>/<path>.json`), and vanilla `cherry_leaves` / `tinted_leaves` PNGs directly from the running client, reloading live on `F3+T`. Zero Mojang textures are bundled.
- **Blended biome and block-texture coloring:** Combines `WorldRead.block_appearance`, `WorldRead.block_tint_at`, and blended `WorldRead.biome_climate_at` so oak, jungle, acacia, dark oak, and mangrove leaves blend naturally across biomes while spruce, birch, cherry, pale oak, azalea, and poplar keep their true colors.
- **Wind, weather, and leaf physics:** `CALM` / `WINDY` / `STORMY` triangular distributions, `SmoothNoise` speed and direction channels, `windlessDimensions`, rain weight, spin ramp, 16-tick fade-out, `0.2x0.2x0.2` swept AABB collision with `stuckInGround`, water buoyancy and flowing-water push, and `minecraft:lava` pops when leaves burn in lava.
- **Block-hit, decay, and snow-cap bursts:** Punching a leaf block drops `0..3` leaves (and `0..6` snow). Decaying leaves burst into `0..maxDecayLeaves` tinted leaves (and `0..2*maxDecayLeaves` snow) using the pre-removal block state. Snowflakes fall in all 12 `VillagerType.SNOW` biomes (including `minecraft:ice_caves`) and from snow-capped trees in any biome.
- **Pause and video-settings aware:** Freezes cleanly when singleplayer is paused (`Minecraft.isPaused()`) and respects `Options.particles()` (`ALL`, `DECREASED`, `MINIMAL`).
- **Native 3-tab config screen and Mod Menu:** `General` (with `Windless Dimensions`), `Leaf Block Settings` (search, localized sort, `*` modified marker, mod-name tooltip, expandable per-block editor), and `Experimental` (with `leafSpawners`). Opens from Mod Menu or `/fallingleaves`.
- **12 locales:** `de_de`, `en_us`, `es_ar`, `es_mx`, `ko_kr`, `pt_br`, `ru_ru`, `tr_tr`, `uk_ua`, `vi_vn`, `zh_cn`, `zh_tw`.

## Commands

All subcommands run locally on the client with Brigadier tab completion:

- `/fallingleaves` or `/fallingleaves config` - open the config screen.
- `/fallingleaves status` - print live particle, wind, filter, pause, event, and atlas stats.
- `/fallingleaves colors` - log resolved RGB colors for all 14 vanilla leaf blocks at your position.
- `/fallingleaves toggle <enabled|wind|vanilla|vanillaTextures|playerPlaced|blockHit|registerParticles|debug>` - toggle an option (`debug` also populates the `fallingleaves:status` F3 entry).
- `/fallingleaves set <option> <value>` - set `leafSize`, `leafLifespan`, `leafSpawnRate`, `coniferLeafSpawnRate`, `snowflakeSpawnRate`, `minimumFreeSpaceBelow`, `startingSpawnRadius`, or `maxDecayLeaves`.
- `/fallingleaves leaf <block_id> <vanilla|regular|conifer|cherry>` - change one block's particle implementation.
- `/fallingleaves spawner <add|remove> <block_state>` - add or remove a custom leaf spawner (e.g. `minecraft:pink_wool` or `minecraft:bamboo[leaves=large]`).
- `/fallingleaves reload` / `/fallingleaves reset` - reload or reset `config/fallingleaves.bcfg`.

## License & Attribution

MIT. See [`LICENSE`](LICENSE), [`LICENSE-UPSTREAM`](LICENSE-UPSTREAM), and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
