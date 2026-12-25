# Changelog

## 2026-12-25 v0.0.1

### Highlights

- **Full Falling Leaves 2.0.9 Port**: You can now run the complete, pure client-side unofficial Marrow port of [Fourmisain/fallingleaves](https://github.com/Fourmisain/fallingleaves) `2.0.9` (MIT) on standalone vanilla Minecraft `26.4.1` and vanilla multiplayer servers, with `56/56` parity rows complete and zero `WorldWrite` capability. Requires Marrow `v0.3.8+` (`SDK_SCHEMA_HASH = 0xEFD215AE648041DD`).
- **Wind, Biome Tinting, and Vanilla Replacement**: Ambient falling leaves now replace vanilla `FallingParticlesLeavesBlock` particles during `animateTick` (while keeping `/particle` working), blend smoothly across biomes, and drift with `CALM`, `WINDY`, and `STORMY` wind across all 14 Minecraft `26.4.1` leaf blocks (including red, orange, and yellow poplar).
- **Hit, Decay, Snow, and Lava Interactions**: Punching or decaying leaf blocks now bursts tinted leaves and snowflakes, snow-capped trees shed snow in any biome, leaves float and drift in flowing water, and leaves touching lava burn up with a `minecraft:lava` pop.
- **Native Config Screen, Mod Menu, and `/fallingleaves`**: Configure all 22 options, search and edit per-leaf settings, and manage `windlessDimensions` and `leafSpawners` from the 3-tab Minecraft-native config screen (via Mod Menu or `/fallingleaves`) with full Brigadier tab completion.

### Particles and Rendering

#### Improvements

- Added all 4 `fallingleaves:*` particle types (`falling_leaf`, `falling_leaf_conifer`, `falling_cherry`, `falling_snow`) registered as `BlockParticleOption` entries with `PART_FLAG_RANDOM_SPRITE`, `PART_FLAG_TRANSLUCENT`, `PART_FLAG_BLOCK_TINT` (on regular and conifer leaves), and `PART_FLAG_CONFIG_GATED` (`registerParticles = false` opt-out in `config/fallingleaves.bcfg`).
- Built a zero-allocation 2,048-slot `Gpu.vfx_draw` particle pool with interpolated position and roll, world-light modulation, back-to-front sorting, and a `0.004`-block ground lift to prevent coplanar Z-fighting.
- Built a dynamic 256x256 RGBA8 sprite atlas loaded at runtime from the active client `ResourceManager`, supporting resource-pack overrides, custom per-block sets (`assets/fallingleaves/particles/block/<ns>/<path>.json`), vanilla `cherry_leaves` and `tinted_leaves` textures (zero bundled Mojang PNGs), and live `F3+T` reloads.
- Suppressed all 6 vanilla ambient leaf particle types during `animateTick` via `Gpu.set_particle_filter` (`PARTICLE_FILTER_SCOPE_ANIMATE_TICK`) and wired `ParticleImplementation.Vanilla` and `alwaysUseVanillaParticles` through `Gpu.spawn_client_particle` (including `ColorParticleOption` tinting for `minecraft:tinted_leaves`).
- Resolved leaf colors from `WorldRead.block_appearance`, `WorldRead.block_tint_at` (with explicit pre-removal `state_id`), and blended `WorldRead.biome_climate_at`.

### Physics, Wind, and Triggers

#### Improvements

- Implemented exact upstream `Wind` (`TriangularDistribution` and `SmoothNoise` channels, 6-minute state cycle, rain and thunder transitions gated by `CLIMATE_FLAG_CAN_HAVE_WEATHER`, `windlessDimensions` override/restore, and reset on level change or config save).
- Implemented exact `FallingLeafParticle` physics: per-type gravity and wind drag, rain weight, spin ramp, 16-tick fade-out, `0.2x0.2x0.2` swept AABB collision with `stuckInGround`, water buoyancy and `FlowingFluid.getFlow` push, and lava removal with `minecraft:lava` emission.
- Wired `WorldRead.client_block_events` for `leavesOnBlockHit` (`CLIENT_BLK_EV_ATTACK_START`, survival and creative) and `maxDecayLeaves` (`CLIENT_BLK_EV_LEAF_DECAY`, tinted from the pre-removal block state).
- Added snowflake spawning for all 12 Minecraft `26.4.1` `VillagerType.SNOW` biomes (including `minecraft:ice_caves`) via zoomed `BiomeClimate.biome_hash` and for snow-capped trees via `WorldRead.heightmap_y(HEIGHTMAP_WORLD_SURFACE)`.
- Added singleplayer pause freezing (`CAMERA_FLAG_PAUSED` / `HUD_BAR_FLAG_PAUSED`) and `Options.particles()` gating (`ALL`, `DECREASED`, `MINIMAL`) via `CLIENT_OPT_PARTICLES`.

### Configuration, UI, and Localization

#### Improvements

- Added all 22 `FallingLeavesConfig` v2 options in `config/fallingleaves.bcfg` (serializing only non-default `leafSettings`), auto-discovery of `#minecraft:leaves` blocks, live `leafSpawners` blockstate matching, and fail-closed `v0 -> v1 -> v2` JSON migration.
- Added the native 3-tab `kit_vanilla` config screen (`General`, `Leaf Block Settings`, `Experimental`) with search, localized sorting, `*` modified markers, mod-name tooltips, per-row reset buttons, high-contrast support, two-step `Escape`, and Mod Menu `SCREEN_EVENT_OPEN_CONFIG` integration.
- Added the declarative Brigadier `/fallingleaves` client command and optional `fallingleaves:status` F3 debug entry when `displayDebugData` is enabled.
- Included all 12 upstream translations (`de_de`, `en_us`, `es_ar`, `es_mx`, `ko_kr`, `pt_br`, `ru_ru`, `tr_tr`, `uk_ua`, `vi_vn`, `zh_cn`, `zh_tw`) and a clean-room 64x64 MIT pixel-art mod icon.
