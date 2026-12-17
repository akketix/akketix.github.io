# Block materials — the texture foundry

`materials.webp` is the one material atlas for the block look. It was rendered on this machine
through **Lemonade** at **`http://127.0.0.1:13305`**, model **`Flux-2-Klein-4B`**, route
`POST /api/v1/images/generations`, `response_format: b64_json`, 4 steps, `cfg_scale` 1.0. Every
sheet is a **512x512** take; the atlas is a fixed **4x2 grid**. The reproducible record is
`textures.manifest.json`: prompt, seed, steps, model, the three check numbers, status, atlas rect,
fallback colour and the sheet's sha256 for every material.

The sheets in `build/blocks/textures/` are gitignored. `<id>.raw.png` is the model's PNG verbatim;
`<id>.png` is the checked sheet; `<id>.take.json` is that take's record. They regenerate from the
prompt and seed in `scripts/blocks/spec.json`. **The artifact is pinned by sha256 even though
regeneration is best-effort**: `textures.manifest.json` records the hash of the committed
`materials.webp`, and `assets.test.ts` recomputes it, so a re-take may differ but the shipped bytes
cannot.

## Regenerating

```bash
python scripts/blocks/textures.py --resume   # reuse takes in build/, generate what is missing
python scripts/blocks/textures.py            # re-take every material (waits for the shared GPU)
python scripts/blocks/textures.py --only wax # one take, no atlas
python scripts/blocks/textures.py --rebuild  # re-pack + re-check from the takes, no GPU
python scripts/blocks/textures.py --check    # verify the committed atlas + manifest, no GPU

node node_modules/vitest/vitest.mjs run src/game/render/blocks
```

The GPU is shared. Before the first load the script polls `/api/v1/health` until no loaded model
reports `is_busy: true` (30 s between polls, 25 minutes before it gives up). It never unloads a
model: `kokoro-v1` and `ACE-Step-Music` belong to other jobs. Unload `Flux-2-Klein-4B` yourself when
the batch is done.

## The prompt shape and the repair

`spec.json` keeps the plan's prefix and suffix verbatim; `{material}` is the material phrase:

```text
seamless tileable {material} texture, top-down, flat, no objects, no shadows, no perspective,
tileable, even diffuse albedo, fills the frame edge to edge, no lighting gradient
+ no vignette, no border, no frame, no text, no logo, no single hero object, no depth of field
```

Flux cannot emit a pixel-wrapping boundary, so a raw take is not a seamless sheet. The foundry
therefore applies a deterministic **32-pixel wrap blend** to the opposite edges (columns, then
rows) before checking. The raw PNG is kept beside the sheet and `seamRepair` is recorded in the
manifest; the checks grade the repaired sheet, which is the thing that ships. A sheet still fails
on baked light, a wrong palette, or any seam the repair did not remove.

## The three checks

All numbers are on RGB in 0..255 units, measured with Pillow:

| check | number | limit |
| --- | --- | --- |
| seam | larger of the wrapped column and row edge comparisons: max per-channel mean `|a-b|`, column 0 vs W-1 and row 0 vs H-1 | **3.0** |
| luminance | max minus min of the mean luminance of a 4x4 grid of tiles | **8.0** |
| palette | mean RGB inside the material's `spec.json` band, every channel | — |

`--check` re-reads the committed atlas, verifies its byte count and sha256, and runs the same three
checks on every accepted atlas cell. It allows a stated comparison tolerance for the lossy-vs-raw
record (seam 3.0, luminance 4.0, mean colour 8.0 per channel); a cell that fails a limit is a
failure.

## The atlas and its encoding

The atlas is **1536x768**, a 4x2 grid of **384 px** cells, **lossless WebP** with a 128-colour
palette per cell, **1,011,434 bytes** (budget **1,258,291** bytes = 1.2 MB), sha256
`af9895022a1b1979d2265050f5eb60be589235957679c6f841f3746caa314e3d`.

The plan's first candidate was a 2048x1024 atlas of 512 px cells at q90. It was rejected by the
checks: lossy WebP filters across cell boundaries, and the decoded cell edges no longer wrap
(seam up to 34 on a 3.0 limit). Raising quality did not fix that. The foundry therefore falls
back to the plan's 1536x768 size and a lossless encoding with a bounded per-cell palette, which
keeps every decoded cell inside the three checks and the whole file inside 1.2 MB. The candidate
search is in `pack_atlas`; it judges decoded bytes, never the in-memory image.

A rejected material is left out of the atlas and its entry names the failed check and number. Its
atlas cell is filled with `fallbackColor`, the same flat colour a runtime must use when a sheet is
missing or rejected.

## Accepted sheets

All eight materials used by `bodies.manifest.json` were accepted on take 1. Numbers below are the
raw sheet checks; `--check` prints the matching decoded-atlas numbers.

| material | seed | seam | luminance spread | mean RGB | atlas rect |
| --- | ---: | ---: | ---: | --- | --- |
| `granite` | 7301 | 0.000 | 1.777 | [150.674, 155.979, 161.024] | [0, 0, 384, 384] |
| `moss` | 7302 | 0.000 | 6.729 | [41.603, 67.845, 19.148] | [384, 0, 384, 384] |
| `gold-leaf` | 7303 | 0.000 | 2.239 | [192.704, 160.300, 3.441] | [768, 0, 384, 384] |
| `bone` | 7304 | 0.000 | 1.566 | [226.963, 221.746, 213.734] | [1152, 0, 384, 384] |
| `coarse-cloth` | 7305 | 0.000 | 1.007 | [112.155, 84.863, 67.405] | [0, 384, 384, 384] |
| `scales` | 7306 | 0.000 | 1.465 | [126.525, 138.019, 125.198] | [384, 384, 384, 384] |
| `rust` | 7307 | 0.000 | 1.780 | [190.989, 83.893, 22.575] | [768, 384, 384, 384] |
| `wax` | 7308 | 0.000 | 2.048 | [247.751, 245.080, 223.087] | [1152, 384, 384, 384] |

**Rejected: none.**

## The guard

`src/game/render/blocks/assets.test.ts` reads the shipped files off disk and asserts: schema
version, eight spec materials, every material named by `bodies.manifest.json` covered, accepted
rects inside the atlas, rejected entries naming a failed check, non-overlapping accepted rects,
the atlas's existence and 1.2 MB budget, and the atlas's computed sha256 against the manifest.