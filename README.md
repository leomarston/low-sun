# Low Sun

A downhill longboard ride through three coastal mountain courses, by **[Brandon Galang](https://x.com/brandongalang)**. This is a recovery of the editable browser artifact, not a claim to authorship.

## Play

- [GitHub Pages standalone version](https://leomarston.github.io/low-sun/) (requires a WebGPU-capable browser and GPU).
- [Original Claude artifact](https://claude.ai/code/artifact/4de92066-9885-4eb8-98aa-cf8b51c2f46b) · [Creator's announcement](https://x.com/brandongalang/status/2135105706399613052)

Use Left/Right to steer, Up to tuck, Space to slide, R to restart and N to switch course. The original supports keyboard and gamepad. C captures a clip if supported.

## Course previews

Original course preview images supplied by the game (not new screenshots captured during this recovery).

| Coast | Canyon | Forest |
|---|---|---|
| ![Coast](start_coast.webp) | ![Canyon](start_canyon.webp) | ![Forest](start_forest.webp) |

[Independent gallery: eight gameplay screenshots](https://neongamewall.com/game/low-sun-longboard) (externally hosted and credited to its reviewer).

## Source

The 32 readable JavaScript ES modules and HTML are directly accessible here: gameplay, tracks, physics, camera, WebGPU shaders, animation, rendering, and sound. No JavaScript library or build step is required. There are 186 supporting asset files, including the three course previews, original prepacked geometry/textures and 50 recorded nonmusical effects. Asset archives are split because of browser upload limits; the original directory tree is preserved.

The original published artifact's runtime wrapper was removed while preserving the game's authored HTML, functionality and credit. No source-map reconstruction or replacement assets. The creator's private development repository, asset authoring tools and referenced `sources.txt` were not available; this is the published artifact's editable browser source, not those missing development files.

### Run locally, without the Claude artifact host

After cloning/downloading the repository, run in its root:

```bash
cat low-sun-assets.zip.part-* > low-sun-assets.zip
sha256sum -c low-sun-assets.sha256
unzip low-sun-assets.zip
sha256sum -c asset-checksums.sha256
python3 -m http.server 8000
```

Open http://localhost:8000 in a WebGPU-capable browser. A modern GPU with graphics acceleration is needed. The archive contains all three local asset directories; no original-host streaming is required.

### Verification

All 32 modules passed syntax checks, 125 images decoded, 12 packed-data slices decompressed with correct expected lengths/CRCs, 11 JSON files parsed, and 50 recorded nonmusic effects passed audio metadata checks. The actual Ride simulation passed a 10-second fixed-step CPU smoke test on Coast, Canyon, and Forest. No rendered playthrough was verified because our cloud browser has no WebGPU graphics adapter.

### Attribution

All original game content and credit remain with Brandon Galang and the respective original asset authors. The requesting account owner reports permission to republish this copy. No new blanket reuse license is granted; the original `sources.txt` attribution list was not present in the published artifact.
