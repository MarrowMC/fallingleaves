# Parity Manifest: `fallingleaves`

- **Upstream:** `https://github.com/Fourmisain/fallingleaves`
- **Version / Branch / Tag:** `2.0.9` / `26.4` / `2.0.9`
- **Pinned Commit SHA:** `7b629fd58248ba64f52a75be9302de836036fe6d` (2026-12-10)
- **License:** MIT (blob `5e5a11083b651efb2f6f980ce5177e991e194634`)
- **Target:** Standalone vanilla Minecraft `26.4.1` on Marrow `v0.3.8+` (`side: .Client`, zero `CAP_WORLD_WRITE`)
- **Verified Snapshot:** `snap-bb690a97` (`SDK_SCHEMA_HASH = 0xEFD215AE648041DD`, `ABI_SCHEMA_HASH = 0x85489C13272F9C82`, `567` opcodes, `56` hooks)
- **Overall Status:** `100%` (`56 / 56` rows `done`, `0` `blocked`, `0` `todo`, `0` stubs)

## Non-Applicable Surfaces (0 in Upstream)

Blocks: 0 | Items: 0 | Creative tabs: 0 | Recipes: 0 | Data/worldgen/tags/loot/advancements: 0 | Entities/effects/fluids: 0 | Keybinds: 0 | Networking (C2S/S2C): 0 | Sounds (`.ogg`/`sounds.json`): 0 | `PortBus`/JEI: 0.

## 1. Particles, Textures, and Resource Packs (11 rows)

| # | Upstream Surface | Details | Status |
| --- | --- | --- | --- |
| 1 | `fallingleaves:falling_leaf` | 5 original 5x5 MIT PNGs (`falling_leaf_1..5.png`) + `particles/falling_leaf.json` + `TBL_PARTICLE` + `Gpu.vfx_draw` | `done` |
| 2 | `fallingleaves:falling_leaf_conifer` | 3 original 5x5 MIT PNGs (`falling_leaf_conifer_1..3.png`) + `particles/falling_leaf_conifer.json` + `TBL_PARTICLE` + `Gpu.vfx_draw` | `done` |
| 3 | `fallingleaves:falling_cherry` | Runtime-loaded vanilla `minecraft:particles/cherry_leaves.json` (`cherry_0..11.png`, 12 sprites, zero bundled Mojang art) + `particles/falling_cherry.json` + `TBL_PARTICLE` | `done` |
| 4 | `fallingleaves:falling_snow` | Original 5x5 MIT PNG (`falling_snow.png`, 1 opaque pixel, `tRNS` verified) + `particles/falling_snow.json` + `TBL_PARTICLE` | `done` |
| 5 | `useVanillaTextures` | Runtime-loaded vanilla `minecraft:particles/tinted_leaves.json` (`leaf_0..11.png`, 12 sprites) for `REGULAR` when no per-block custom set exists | `done` |
| 6 | Custom per-block sprite sets | `assets/fallingleaves/particles/block/<ns>/<path>.json` loaded via `Data.{list,read}_data_resource(DATA_DOMAIN_CLIENT)` + `image.decode_png_rgba8` | `done` |
| 7 | Resource-pack sprite overrides | Topmost stack layer (`depth - 1`) for `falling_leaf`, `falling_leaf_conifer`, `falling_snow`; vertical animation strips cropped to frame 0 | `done` |
| 8 | Live `F3+T` resource-pack reload | `Mc264DataResources.invalidateClient()` runs before `appearance_epoch` bumps; rebuilds 256x256 atlas, destroys old GPU texture, clears `AppearanceCache`, refreshes localized leaf rows (verified live: `atlas=1 -> 2, r=1`) | `done` |
| 9 | `/particle` `BlockParticleOption` & flags | All 4 registered with `PART_FLAG_OVERRIDE_LIMITER`, `PART_FLAG_PHYSICS`, `PART_FLAG_RANDOM_SPRITE`, `PART_FLAG_TRANSLUCENT`, `PART_FLAG_BLOCK_STATE` (plus `PART_FLAG_BLOCK_TINT` on `falling_leaf` and `falling_leaf_conifer`); verified live via `/particle fallingleaves:*{block_state:...}` | `done` |
| 10 | `registerParticles = false` | `PART_FLAG_CONFIG_GATED` reads `config/fallingleaves.bcfg`; verified live across relaunch (`Unknown particle 'fallingleaves:falling_leaf'` while ambient rendering stays active) | `done` |
| 11 | `assets/fallingleaves/icon.png` | Upstream Fabric screenshot excluded; replaced with clean-room 64x64 MIT pixel-art icon (see `THIRD_PARTY_NOTICES.md`) | `done` |

## 2. Physics, Rendering, and Wind (13 rows)

| # | Upstream Surface | Details | Status |
| --- | --- | --- | --- |
| 12 | `FallingLeafParticle` init params | Exact per-type `gravity`, `windCoefficient`, `maxRotateTime` (`60..140`), `maxRotateSpeed`, initial `roll`, `quadSize` (halved for `CHERRY`, 50% `1.5x`), zero init velocity | `done` |
| 13 | Fade-out & lifespan | `FADE_DURATION = 16` (`age >= lifetime + 1 - 16`, `alpha -= 1/16`), removed at `age >= lifetime` | `done` |
| 14 | Gravity & rain weight | `yd -= 0.04 * (gravity + (isRaining && seesSky ? 0.04 : 0))` | `done` |
| 15 | Airborne spin & wind lag | Spin ramp when `!onGround`, `rotateTime = 0` when `onGround`, `vel += (wind - vel) * windCoeff / 60` | `done` |
| 16 | AABB collision & `stuckInGround` | `0.2x0.2x0.2` swept AABB (Y then X/Z) via `block_facts` + `block_boxes`, clears `xd`/`zd` on hit, freezes when `onGround && |dy| < 1e-5` | `done` |
| 17 | Water entry, buoyancy & friction | `waterY >= y - 0.1`, snap if `|waterY - y| < 0.2`, damping `(0.5, 0.1, 0.5)`, buoyancy `depth * windCoeff / 30`, `WATER_FRICTION = 0.075` | `done` |
| 18 | Flowing water push | Exact `FlowingFluid.getHeight` and `getFlow` (using `#minecraft:blocks_fluid_flow`), scaled by `0.4`, lag `windCoeff / 60` | `done` |
| 19 | Lava removal & `ParticleTypes.LAVA` | Removes leaf when `lavaY >= y` and emits `minecraft:lava` via `Gpu.spawn_client_particle` (verified live: `lava=27/27`) | `done` |
| 20 | `SingleQuadParticle` rendering | Camera-facing billboard with interpolated `pos` & `roll` (matches upstream `SingleQuadParticle`), `GPU_MAT_VFX_ALPHA`, world-light curve, back-to-front sort, `0.004` ground anti-Z-fight lift, zero-alloc `@budget(max_heap_allocs: 0)` | `done` |
| 21 | `Wind` states & `TriangularDistribution` | `CALM(0.05,0.05,0.2)`, `WINDY(0.05,0.3,0.7)`, `STORMY(0.05,0.6,1.1)`, 7200-tick duration, rain (`>0.2`) & thunder (`>0.9`) transitions gated by `CLIMATE_FLAG_CAN_HAVE_WEATHER` | `done` |
| 22 | `SmoothNoise` channels | `velocityNoise` (40 t smoothstep), `directionTrendNoise` (36000 t lerp), `directionNoise` (200 t smoothstep `[-TAU/8, +TAU/8]`) | `done` |
| 23 | `windEnabled`, `windlessDimensions`, reset | Overrides to `CALM` and restores `originalState`; resolves vanilla & custom dims via `WorldIdentity`/`dimension_name`; resets on `setLevel` (`dim_epoch`/`world_epoch`) and config save | `done` |
| 24 | `Minecraft.isPaused()` & `Options.particles()` | Freezes `Wind`, pool, `animateTick`, and event polling via `CAMERA_FLAG_PAUSED` / `HUD_BAR_FLAG_PAUSED` (verified live: `paused=16` on `PauseScreen`, `77` after `F3+T`); honors `CLIENT_OPT_PARTICLES` (`ALL`/`DECREASED`/`MINIMAL`, verified live `opt=MINIMAL tot=0`) and `CLIENT_OPT_BIOME_BLEND_RADIUS` | `done` |

## 3. Spawning, Tinting, and Triggers (15 rows)

| # | Upstream Surface | Details | Status |
| --- | --- | --- | --- |
| 25 | `ClientLevel.animateTick` sampling | 667 triangular samples at radius 16 + 667 at radius 32 around player block pos | `done` |
| 26 | Suppress/replace vanilla `FallingParticlesLeavesBlock` | `Gpu.set_particle_filter` (`PARTICLE_FILTER_SUPPRESS`, `PARTICLE_FILTER_SCOPE_ANIMATE_TICK`) across all 6 vanilla leaf particle types (`tinted_leaves`, `cherry_leaves`, `pale_oak_leaves`, `red/orange/yellow_poplar_leaves`); cleared when disabled/disconnected/shutdown; `/particle` and `spawn_client_particle` still pass through | `done` |
| 27 | `ParticleImplementation.VANILLA` & `alwaysUseVanillaParticles` | Enforces `isFaceFull(below, UP)` on `animateTick` (`LeafTickMixin2.skipCheck`) and emits `ParticleUtils.spawnParticleBelow` (`y - 0.05`) via `Gpu.spawn_client_particle` (with `PARTICLE_FLAG_TINT` + `argb_to_rgba` for `tinted_leaves`, incl. `azalea` `0xFF70922D` and `block_tint_at` for `birch`/decaying leaves; verified live `van=16/16`) | `done` |
| 28 | `dropFromPlayerPlacedBlocks` | Checks `persistent=true` blockstate property | `done` |
| 29 | `startingSpawnRadius` | Chebyshev `max(|dx|, |dy|, |dz|) < startingSpawnRadius` (`0..=23`) | `done` |
| 30 | `minimumFreeSpaceBelow` & `hasRoomForLeafParticle` | Rejects leaf block directly below; checks `AABB(x-0.1, y - min*0.5, z-0.1, x+0.1, y, z+0.1)` against `block_boxes` (verified with bottom/top slabs) | `done` |
| 31 | Opaque block spawn offset | `y = pos.y - (canOcclude ? 0.1 : 0.0)` via `BLOCK_OCCLUDES` | `done` |
| 32 | `decaySpawnRateFactor` | Multiplies chance when `is_leaf && distance == 7 && !persistent` (matches `LeavesBlock.isRandomlyTicking`) | `done` |
| 33 | `Seasons` (`fall`/`winter` factors) | `Season` enum + `fallSpawnRateFactor` (`1.8`) + `winterSpawnRateFactor` (`0.1`) + `Summer` snow guard; `current_season = .None` matching upstream `2.0.9` | `done` |
| 34 | `leafSpawners` (`BlockMixin`) | `ns:path` and `ns:path[k=v,...]` property matching (live, no restart required), auto-added to `leafSettings` | `done` |
| 35 | `spawnSnowParticles` (biome) | All 12 MC `26.4.1` `VillagerType.SNOW` biomes (including `minecraft:ice_caves`) via zoomed `BiomeClimate.biome_hash` (with `Data.registry_ids` fallback) | `done` |
| 36 | `spawnSnowParticles` (snow-capped trees) | `WorldRead.heightmap_y(HEIGHTMAP_WORLD_SURFACE)` checks `hy - 1` for `snow`, `snow_block`, `powder_snow`, and modded `SnowLayerBlock`/`PowderSnowBlock` subclasses (verified live in plains: `snw=3`) | `done` |
| 37 | Block texture color & biome tint | `WorldRead.block_appearance` (`FACE_DOWN` + fallback, `byg` overlay, constant spruce/birch tints) + `WorldRead.block_tint_at` (explicit `state_id`) + blended `WorldRead.biome_climate_at` (verified live `blended=true`: plains `#45641B`, jungle `#1C6D06`, savanna `#656018`, swamp `#3E4121`) | `done` |
| 38 | `leavesOnBlockHit` (`AttackBlockCallback`) | `WorldRead.client_block_events` (`CLIENT_BLK_EV_ATTACK_START`) -> `handle_leaf_block_hit_live` (`Binomial(3, 0.5)` leaves + `Binomial(6, 0.5)` snow; verified live in survival and creative) | `done` |
| 39 | `maxDecayLeaves` (`LeavesBlock.randomTick`) | `WorldRead.client_block_events` (`CLIENT_BLK_EV_LEAF_DECAY`) -> `handle_leaf_decay_live` (`Binomial(N, 0.5)` leaves + `Binomial(2N, 0.5)` snow, `spawnInsideBlock = true`, tinted via pre-removal `state_id`; verified live `dec=23/99`) | `done` |

## 4. Config, Defaults, GUI, Commands, Metadata, and Localization (17 rows)

| # | Upstream Surface | Details | Status |
| --- | --- | --- | --- |
| 40 | `ConfigDefaults` (14 MC `26.4.1` leaves) | Exact `REGULAR`/`CONIFER`/`VANILLA` and `spawnRateFactor` (`jungle=0`, `cherry=10`, `pale_oak=2`, `spruce=CONIFER`, 3 poplars + 2 azaleas = `VANILLA`) | `done` |
| 41 | `ConfigDefaults` modded lists | All 19 `isConifer` IDs and all 6 `spawnRateFactor == 0` shrub/palm IDs | `done` |
| 42 | Auto-populate `#minecraft:leaves` | Preloads 14 vanilla leaves; syncs `Data.registry_ids("minecraft:block")` + `Data.tag_has("minecraft:leaves")` and refreshes on `data_revision` | `done` |
| 43 | All 22 `FallingLeavesConfig` v2 options | Exact defaults, bounds, and `validatePostLoad` sanitization (plus `displayDebugData` debug logs & `fallingleaves:status` F3 `DEBUG_SCREEN_ENTRY`) | `done` |
| 44 | `LeafSettingsTypeAdapter` | Serializes only non-default `leafSettings` entries (`.bcfg` and JSON) | `done` |
| 45 | `GsonConfigSerializerMixin` | Empty/whitespace/null/malformed JSON returns defaults without trapping | `done` |
| 46 | Config v0 -> v1 -> v2 migration | `parse_config_json` migrates v0 (`leafSize * 50`, `coniferLeafIds`) and v1 (drops old spawn rates, preserves all other options) | `done` |
| 47 | `.bcfg` persistence & reload | `config/fallingleaves.bcfg` via `marrow.Save.cfg_get`/`cfg_set`, verified across save/quit/relaunch | `done` |
| 48 | Config screen: `General` tab | 6 toggles, 6 notched sliders, per-row `R` reset, tooltips, editable `windlessDimensions` list | `done` |
| 49 | Config screen: `Leaf Block Settings` tab | Search box + clear, localized sort (`TranslationComparator`), `*` modified marker, mod-name tooltip (`Core.mod_name_for_namespace`), expandable 4-field editor (`0%..1500%` step `10%`), per-entry `R` reset | `done` |
| 50 | Config screen: `Experimental` tab | 3 validated float fields, 2 notched sliders, `registerParticles` toggle, editable `leafSpawners` list, tooltips | `done` |
| 51 | Config screen: UX & safety | `Reset` / `Cancel` / `Done`, two-step `Escape`, backdrop capture, exclusion rect, `ui.high_contrast`, no ghost screen on disconnect/reload | `done` |
| 52 | Mod Menu integration (`FallingLeavesMenu`) | `MCAT` metadata, `has_config_screen: true`, `HOOK_SCREEN_LIFECYCLE` `SCREEN_EVENT_OPEN_CONFIG` (`open_local_screen_ex` over `TitleScreen`/menus); verified live co-loaded with `modmenu` | `done` |
| 53 | Brigadier `/fallingleaves` client command | `commands: [...]` (`MCMD`), verified non-red with completions in `ChatScreen` (`config`, `reload`, `reset`, `status`, `colors`, `toggle`, `set`, `leaf`, `spawner`) | `done` |
| 54 | Localization (12 locales) | All 12 upstream `lang/*.json` files (`517` `mloc2` entries total, 0 em dashes, 0 raw keys in UI) | `done` |
| 55 | Dual-resolution layout | Verified live at `1280x720` (`guiScale: 2`, `445/445`) and `3440x1440` (`guiScale: 3`, `175/175`), plus `tests/e2e/golden/*.png` | `done` |
| 56 | Sandbox & zero-alloc invariants | `marrow check . --strict-wiring` and `marrow check --sandbox` (0 violations); `13/13` `marrow test` incl. `@budget(max_heap_allocs: 0)` | `done` |
