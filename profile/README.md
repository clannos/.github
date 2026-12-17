# Clannos

**Big Tech mapped the world and hid the edit button. Not anymore.**

Finished, editable 1:1 metric 3D cities for film & VFX, games, robotics & embodied AI, computer vision, and traffic intelligence.

[clannos.com](https://clannos.com/) · [Explore & Download San Francisco](https://clannos.com/sf/) · [San Francisco Repo](https://github.com/clannos/san-francisco-blender) · [Hugging Face Clean Base Dataset](https://huggingface.co/datasets/clannos/san-francisco-clean-base)

**Private compiler. Open 3D cities (CC BY 4.0 on Clannos contributions).**

Built on `clannos-urban-ontology/v1` with deterministic verification and core urban invariants specified in Lean 4, our private compiler turns public civic and survey data into **1:1 cities with watertight building solids on measured terrain** and audited provenance.

## Start at Market Street and Third

1. Open [clannos.com/sf/](https://clannos.com/sf/) to inspect 52 civic and survey layers in your browser (Tonal Clay + Dark-Glass Survey X-Ray) and check the live **Licence X-Ray** (`317` SF sources audited: `150` GREEN, `123` AMBER held, `44` RED blocked).
2. Choose **Downloads → Download Market Street Block (.glb)** (`0.41 MB`, `39` inferred buildings + measured terrain) — or download any of the `19` Clean Base regional ZIPs (`556` of `579` SF districts, `128.45 MB` total). No sign-up, email, or payment.
3. In **Blender 4.5 LTS**, use **File → Import → glTF 2.0** at default scale (`1` unit = `1` metre), press `Home`, frame a camera, and start creating.

## San Francisco Proof

| Check | Result |
| --- | --- |
| Market Street Block | Build `cd1362f1140e` · `408,372` bytes (`0.41 MB`) · `39` separate inferred buildings on measured 2023 USGS terrain |
| Regional coverage | `556/579` districts exported · `453` full terrain · `103` partial terrain · `23` outside 2023 USGS survey |
| Clean Base packs | `19` regional ZIPs · each under `18.5 MB` · `128.45 MB` total (`128,445,052` bytes) |
| Geometry | `92,778` inferred roof components yielded `99,517` watertight building solids after district cuts |
| Building checks | `0` floating · `0` non-manifold |
| Shared terrain seams | `0.000 m` maximum gap across `1,040` tested `4 m` shared terrain seam pairs (missing ground stays open) |
| Import helper | `import_full_sf_clannos.py` dual-licensed `MIT OR GPL-3.0-or-later` · verified in Blender 4.5.16 LTS |
| Licence X-Ray | `317` SF sources audited · `150` GREEN · `123` AMBER held · `44` RED blocked |

## Reuse & Licences

- **3D Clean Base Geometry & Guides:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) covers **Clannos contributions only**. Commercial use is welcome — keep credits, notices, source links, and describe your edits. Underlying 2023 USGS 3DEP data stay in the U.S. public domain. Optional Municipal Extras (`DataSF ODC-PDDL-1.0`, on `clannos.com/sf/` only) are excluded from Clean Base packs, GitHub, and Hugging Face.
- **Blender Import Helper (`import_full_sf_clannos.py`):** Dual-licensed **`MIT OR GPL-3.0-or-later`** (full licence texts bundled in `LICENSES/`).
- **Private IP:** The Clannos compiler, ontology, web app, AI models, and `CLANNOS™` brand marks remain proprietary (All Rights Reserved, `© 2026 CLANNOS LTD, SC881592`).

## Coming Soon

Zero-download bounding-box slicer, hosted MCP for AI agents, robotics & CV exports (`MJCF`, `URDF`, `OpenUSD`, `3D GeoJSON` + CRS metadata), and Clannos Studio & Creator Marketplace. Open an issue in [`san-francisco-blender`](https://github.com/clannos/san-francisco-blender/issues) to request your city or export format!
