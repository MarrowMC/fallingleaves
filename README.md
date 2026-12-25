# Falling Leaves (Unofficial Marrow Port)

Unofficial [Marrow](https://marrowmc.com) port of [Fourmisain/fallingleaves](https://github.com/Fourmisain/fallingleaves) (`v2.0.9`, MIT) written in Blood for standalone vanilla Minecraft `26.4.1`.

> **Disclaimer:** This is an unofficial port. It is not made by, endorsed by, or affiliated with Fourmisain, BrekiTomasson, RandomMcSomethin, or Mojang Studios.

![Falling Leaves on standalone Minecraft 26.4.1](docs/cover.webp)

## Status

**In progress (`BLOCKED_ON_CORE`, no `v0.0.1` release tagged yet).**

The pure client-side (`side: .Client`, zero `CAP_WORLD_WRITE`) working slice builds, passes `12/12` unit and `SimHost` tests (including `@budget(max_heap_allocs: 0)` hot paths), passes `marrow check --sandbox` on the packed `.marrow`, and passes live headless Minecraft `26.4.1` E2E at both `1280x720` (`262/262`, with save/quit/relaunch) and `3440x1440` (`134/134`).

See [`PARITY.md`](PARITY.md) for the full 56-row checklist (`45` done, `11` awaiting Marrow core primitives: `GAP-VIS-01`, `GAP-VIS-02`, `GAP-VIS-05`, `GAP-VIS-06`, and `GAP-FL-01..04`).

## Features Implemented

- **All 4 particle types:** `fallingleaves:falling_leaf`, `falling_leaf_conifer`, `falling_cherry`, and `falling_snow` (registered in `TBL_PARTICLE` and rendered through a zero-allocation 2,048-slot `Gpu.vfx_draw` pool with world-light modulation and back-to-front sorting).
- **Dynamic `ResourceManager` sprite atlas:** Loads the 9 MIT 5x5 sprites, resource-pack overrides, custom per-block sets (`assets/fallingleaves/particles/block/<ns>/<path>.json`), and vanilla `cherry_leaves` / `tinted_leaves` PNGs directly from the running client at runtime. Zero Mojang textures are bundled.
- **Real block-texture and biome coloring:** Uses `WorldRead.block_appearance` and `WorldRead.biome_tints` across all 14 Minecraft `26.4.1` leaf blocks (including red, orange, and yellow poplar), modded `#minecraft:leaves`, and custom `leafSpawners`.
- **Exact `Wind` and `FallingLeafParticle` physics:** `CALM` / `WINDY` / `STORMY` triangular distributions, `SmoothNoise` speed and direction channels, rain/thunder transitions, `windlessDimensions`, rain weight, spin ramp, 16-tick fade-out, `0.2x0.2x0.2` swept AABB collision with `stuckInGround`, water buoyancy and flowing-water push, and lava removal.
- **Full v2 config and migration:** All 22 `FallingLeavesConfig` fields persisted in `config/fallingleaves.bcfg` (serializing only non-default `leafSettings`), plus fail-closed `v0 -> v1 -> v2` JSON migration and empty-config fallback.
- **Native 3-tab config screen:** `General`, `Leaf Block Settings` (search, localized sort, `*` modified marker, mod-name tooltip, expandable per-block editor), and `Experimental` (including `leafSpawners` with blockstate properties). Supports Mod Menu via `has_config_screen: true` and `SCREEN_EVENT_OPEN_CONFIG`.
- **Brigadier client command:** `/fallingleaves [config|reload|reset|status|colors|toggle|set|leaf|spawner]`.
- **12 locales:** `de_de`, `en_us`, `es_ar`, `es_mx`, `ko_kr`, `pt_br`, `ru_ru`, `tr_tr`, `uk_ua`, `vi_vn`, `zh_cn`, `zh_tw`.

## License & Attribution

MIT. See [`LICENSE`](LICENSE), [`LICENSE-UPSTREAM`](LICENSE-UPSTREAM), and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
