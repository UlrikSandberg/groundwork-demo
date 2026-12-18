# Textures

Each material in `house.json` with `"texture": "<name>"` loads maps from `public/textures/<name>/`:

```
public/textures/<name>/color.jpg       (sRGB base colour)        required
public/textures/<name>/normal.jpg      (OpenGL-style normal map) optional
public/textures/<name>/roughness.jpg                              optional
public/textures/<name>/ao.jpg          (ambient occlusion)       optional
```

The available sets are listed in `manifest.json`, which the app reads at start-up. Folders missing from
the manifest fall back to the material's flat `color`.

## Automatic download

```bash
npm run textures        # 1K JPG
npm run textures -- 2K  # sharper, ~4x larger
```

`npm run textures` also builds two floor textures that ambientCG doesn't have ready-made
(`scripts/compose-textures.mjs`, run on its own with `node scripts/compose-textures.mjs`). It uses
headless Chrome, so set `CHROME_PATH` if Chrome isn't found:

- **`oak-planks`:** 26 cm oak planks of random lengths with fine joints, cut from Wood098. One repeat
  is 8 planks across (2.08 m) and 4.16 m long.
- **`marble-tiles`:** grey 60 × 60 cm marble-look tiles with white veins and 2 mm grout, cut from
  Marble012. One repeat is 4 × 4 tiles (2.4 m).

A fixed random seed means every run produces the same images.

## Manual download

All textures are **CC0** from [ambientCG](https://ambientcg.com):
1. Download the "1K-JPG" zip of each asset below.
2. Copy `*_Color.jpg` → `color.jpg`, `*_NormalGL.jpg` → `normal.jpg`, `*_Roughness.jpg` → `roughness.jpg` and `*_AmbientOcclusion.jpg` → `ao.jpg`.
3. Add an entry to `manifest.json`, e.g. `"brick": { "color": "color.jpg", "normal": "normal.jpg", "roughness": "roughness.jpg" }`.

| Folder | ambientCG asset | Direct zip |
| --- | --- | --- |
| `brick` | [Bricks101](https://ambientcg.com/a/Bricks101) | https://ambientcg.com/get?file=Bricks101_1K-JPG.zip |
| `render` | [Plaster001](https://ambientcg.com/a/Plaster001) | https://ambientcg.com/get?file=Plaster001_1K-JPG.zip |
| `timber-cladding` | [WoodSiding008](https://ambientcg.com/a/WoodSiding008) | https://ambientcg.com/get?file=WoodSiding008_1K-JPG.zip |
| `roof-tiles` | [RoofingTiles013A](https://ambientcg.com/a/RoofingTiles013A) | https://ambientcg.com/get?file=RoofingTiles013A_1K-JPG.zip |
| `roof-membrane` | [Asphalt033](https://ambientcg.com/a/Asphalt033) | https://ambientcg.com/get?file=Asphalt033_1K-JPG.zip |
| `wood-floor` | [WoodFloor040](https://ambientcg.com/a/WoodFloor040) | https://ambientcg.com/get?file=WoodFloor040_1K-JPG.zip |
| `paving` | [PavingStones128](https://ambientcg.com/a/PavingStones128) | https://ambientcg.com/get?file=PavingStones128_1K-JPG.zip |
| `grass` | [Grass001](https://ambientcg.com/a/Grass001) | https://ambientcg.com/get?file=Grass001_1K-JPG.zip |
| `meadow` | [Grass004](https://ambientcg.com/a/Grass004) | https://ambientcg.com/get?file=Grass004_1K-JPG.zip |
| `hedge` | [Moss002](https://ambientcg.com/a/Moss002) | https://ambientcg.com/get?file=Moss002_1K-JPG.zip |
| `gravel` | [Gravel022](https://ambientcg.com/a/Gravel022) | https://ambientcg.com/get?file=Gravel022_1K-JPG.zip |
| `corten` | [Rust004](https://ambientcg.com/a/Rust004) | https://ambientcg.com/get?file=Rust004_1K-JPG.zip |

To use a different texture, change the asset in `scripts/fetch-textures.mjs` (or drop your own
files into a folder and add it to `manifest.json`). Then set the material's `tileSize` to the
real-world size of one tile. For example, the brick set shows 24 courses, which at the Danish
66.7 mm course height is 1.6 m tall.

[Poly Haven](https://polyhaven.com/textures) (also CC0) works the same way. Use its "nor_gl" map as `normal.jpg`.
