# Third-Party Notices

This repository is an **unofficial Marrow port** of **Falling Leaves** in Blood for standalone vanilla Minecraft `26.4.1`. It is not made by, endorsed by, or affiliated with Fourmisain, BrekiTomasson, RandomMcSomethin, or Mojang Studios.

## Upstream Project

- **Name:** Falling Leaves
- **Authors:** Fourmisain, BrekiTomasson, RandomMcSomethin
- **Repository:** https://github.com/Fourmisain/fallingleaves
- **Branch / Tag:** `26.4` / `2.0.9`
- **Pinned Commit SHA:** `7b629fd58248ba64f52a75be9302de836036fe6d` (2026-12-10)
- **License:** MIT (`Copyright (c) 2020 RandomMcSomethin`)
- **License Blob SHA:** `5e5a11083b651efb2f6f980ce5177e991e194634` (copied verbatim to `LICENSE-UPSTREAM`)
- **Nested License Audit:** No nested `LICENSE*`, `COPYING*`, `NOTICE*`, or `CREDITS*` files exist in the upstream tree. No non-MIT license headers appear in `src/`. All 12 language files, 3 particle descriptor JSONs, and 9 particle PNGs are covered by the root MIT license.

## Retained Upstream MIT Assets

- `assets/fallingleaves/lang/*.json` (12 locales, all valid JSON, zero em dashes): `de_de` (55 keys), `en_us` (55 keys), `es_ar` (55 keys), `es_mx` (41 keys), `ko_kr` (27 keys), `pt_br` (38 keys), `ru_ru` (36 keys), `tr_tr` (38 keys), `uk_ua` (38 keys), `vi_vn` (43 keys), `zh_cn` (46 keys), `zh_tw` (45 keys).
- `assets/fallingleaves/particles/`: `falling_leaf.json`, `falling_leaf_conifer.json`, `falling_snow.json`.
- `assets/fallingleaves/textures/particle/` (9 original 5x5 MIT PNGs, 0 exact SHA-256 matches against `minecraft-26.4.1-client.jar`):
  - `falling_leaf_1.png` (`F6F6E218641C947AE0B5CB57C466CE1C482023DE7FFED041EAE9A84886DDD12A`, max 5x5 alpha IoU `0.643`)
  - `falling_leaf_2.png` (`25669EA30A3C4B1211B9E17687248F0B8CAB025DD77401D3F7B0A3899DAC19F6`, max 5x5 alpha IoU `0.600`)
  - `falling_leaf_3.png` (`0A7544E4400A1FFBF0D277A55350867412BEDED216392C433E1A02E1325E9079`, max 5x5 alpha IoU `0.600`)
  - `falling_leaf_4.png` (`AE4C9949F6C9A7A44FC342EEB3A0BDF3E6571BF2001F1E99914B5EB52CAE4EEF`, max 5x5 alpha IoU `0.562`)
  - `falling_leaf_5.png` (`8D59F8F1104A8C16D69DA88CAD2193082CD511E7C31905A5E4246719770D8AFE`, max 5x5 alpha IoU `0.562`)
  - `falling_leaf_conifer_1.png` (`995205519928E8E95651FDE0B75075112CEBD81A110A1AF2329CF4EF22B48EA2`, max 5x5 alpha IoU `0.438`)
  - `falling_leaf_conifer_2.png` (`3664EA73827C468C43EEDFF5C4A52D7D0C11257CA7239F2AE886EB30E0B137E1`, max 5x5 alpha IoU `0.600`)
  - `falling_leaf_conifer_3.png` (`577660AF20DE2703AAEC01C3CE3832230CA44115A9E3169D82C6609DDD73E485`, max 5x5 alpha IoU `0.867` vs `leaf_6.png`; verified committed upstream on `2021-01-12` in `3d82276a` and last touched `2021-08-13` in `a8cba0b1`, over four years before Minecraft added `leaf_6.png` in `1.21.5`)
  - `falling_snow.png` (`0A5F3DE0DA93495E37D6380B88C26249ACB87FA15BD5AE7EF2B64CD02FD04DCF`, single white pixel at `(2, 2)`, max 5x5 alpha IoU `0.071`)

## Added Files (No Bundled Mojang Art)

- `assets/fallingleaves/particles/falling_cherry.json`: descriptor listing `minecraft:cherry_0` through `minecraft:cherry_11` so `TBL_PARTICLE` binds a valid sprite set at runtime without bundling any Mojang PNGs.
- At runtime, `ParticleImplementation.CHERRY` and `useVanillaTextures` read `minecraft:particles/cherry_leaves.json` and `minecraft:particles/tinted_leaves.json` (and their PNGs) directly from the user's running Minecraft `ResourceManager` via `marrow.Data.read_data_resource`. Zero Mojang textures are stored in this repository.

## Excluded Upstream Files and Clean-Room Replacements

1. **`assets/fallingleaves/icon.png` (EXCLUDED and replaced):**
   - Upstream's 480x480 `icon.png` (`5C1F2228958E15C74BBA7FFD099BA0BD6E7155CB323A13E4334E9438899B8BAE`) is an in-game screenshot taken on Fabric depicting vanilla Minecraft blocks.
   - It is excluded and replaced with an original 64x64 MIT pixel-art icon composed by MarrowMC from a dark-forest beveled backdrop and the retained MIT 5x5 leaf sprites.
2. **Example archive, build tooling, and Fabric metadata (EXCLUDED):**
   - `CustomFallingLeavesTexturesExample.zip`, `gradle/`, `gradlew`, `gradlew.bat`, `build.gradle`, `settings.gradle`, `gradle.properties`, `jitpack.yml`, `fabric.mod.json`, `fallingleaves.mixins.json`, and `fallingleaves.accesswidener` were not copied or executed.

## Upstream Credits

- Fourmisain, BrekiTomasson, and RandomMcSomethin (Falling Leaves authors and maintainers).
- Texaliuz (Argentine Spanish `es_ar` translation) and all upstream translation contributors.
- `user11681` and `TehNut` (credited in upstream `README.md`).
