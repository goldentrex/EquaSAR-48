# EquaSAR-48: Benchmark Prompts, Dataset Manifests, and Typed Operator Schemas

**Current version: v2.0** (v1.0 is superseded, see [Versions](#versions))

Official benchmark specification for:

> **Physics Verification and Calibration for LLM-Generated SAR Workflows**  
> Victor Gaya, Michael Dellaiera, and Koen Mouthaan  
> *Microwave Laboratory, Department of Electrical and Computer Engineering, National University of Singapore*  
> Submitted to IEEE IGARSS 2027

This repository releases the **EquaSAR-48** benchmark prompts, the public Sentinel-1 / Sen1Floods11 / OpenSARShip 2.0 dataset manifests, typed GRD/SLC operator JSON schemas, the verifier threshold specification, and the evaluated LLM configurations. *(The PhysSAR verifier and agent source code remains private pending institutional clearance.)*

![EquaSAR-48 v2.0 study sites and Sentinel-1 VV backscatter thumbnails](assets/equasar48_sites_overview.png)
*The 8 non-overlapping EquaSAR-48 v2.0 tiles (20.48 × 20.48 km, EPSG:32648, 10 m) across Singapore, Johor (Malaysia) and Batam (Indonesia), with tile-centre incidence angles (ASC/DESC) and calibrated VV backscatter from the 30 Dec 2025 ascending scene.*

---

## Repository Contents

| File | Description |
|---|---|
| [`equasar48_prompts.json`](equasar48_prompts.json) | **v2.0 prompt file.** All 48 tasks (8 sites × 3 workflows × 2 passes): `W1` calibration/despeckling, `W2` monsoon inundation, `W3` maritime CFAR. Gives the scene ID, UTM/WGS84 bounds, incidence angle, calibration constant, 1024 × 1024 diagnostic ROI, split (12 standard / 36 stressed) and `intended_stressor` label for each task. |
| [`DATASET_README.txt`](DATASET_README.txt) | Full description of the `.npz` stacks: CRS, orientation, arrays, scene ID per array, calibration, site table and stressor list. |
| [`CHANGELOG.md`](CHANGELOG.md) | What changed from v1.0 to v2.0 and why. |
| [`tiles_v2.json`](tiles_v2.json) | The 8 v2.0 tile bounds (EPSG:32648) and the landmark each tile contains. |
| [`system_prompts.json`](system_prompts.json) | `Zero-Shot`/`Exec-ReAct` and `Physics-Prompt` system prompts, plus the user prompt template shared by all evaluated LLMs. |
| [`operator_schema.json`](operator_schema.json) | JSON Schema for `PipelineDAG`, the 6 GRD operators, the 3 complex-only SLC operators (invalid on GRD), and the canonical GRD operator order. |
| [`downstream_manifests.json`](downstream_manifests.json) | Public splits for downstream validation: Sen1Floods11 (dev rule + 25 test chip IDs), OpenSARShip 2.0 Singapore Strait (4 scenes, 431 AIS references) and the known-empty Weibull CFAR simulation. |
| [`verifier_and_models_spec.json`](verifier_and_models_spec.json) | Verifier thresholds, simulation parameters and seeds, and model IDs / decoding settings. |
| [`v1.0_superseded/`](v1.0_superseded/) | The v1.0 prompt file, kept for reference only. |

---

## Dataset Download (Google Drive)

The 8 v2.0 site stacks (`2048 × 2048` at 10 m, ~478 MB total), the prompt file and the dataset readme are on Google Drive:

- **Google Drive folder:** https://drive.google.com/drive/folders/1qW7HwVs2cUrpBzCYRzMVY9S3LzBW5Rnn

The v1.0 files are in the `v1.0_superseded/` subfolder of the same Drive folder. Do not use them for new work.

**Grid.** EPSG:32648, north-up: row 0 is the northern edge and column 0 is the western edge. No two tiles overlap. GRD data are ellipsoid-projected (no RTC, no thermal-noise removal).

**Scenes** (shared by all 8 sites):

| Key | Scene ID |
|---|---|
| `asc_dry` | `S1A_IW_GRDH_1SDV_20250925T112533_20250925T112558_061143_079F6C` |
| `asc_monsoon` | `S1A_IW_GRDH_1SDV_20251230T112528_20251230T112553_062543_07D68E` |
| `desc_dry` | `S1A_IW_GRDH_1SDV_20250926T224808_20250926T224833_061165_07A04B` |
| `desc_monsoon` | `S1A_IW_GRDH_1SDV_20251231T224803_20251231T224828_062565_07D762` |

**Arrays in each `<SITE>.npz`:**
- `dn_vv_<key>`, `dn_vh_<key>`: `(2048, 2048)` `uint16` GRD digital numbers
- `cal_sigma0_lut_<key>`: `(2048,)` `float32` per-column sigmaNought LUT `A(c)`. Recommended calibration: σ⁰ = (DN / A(c))²
- `cal_db_<key>`: scalar `float32` = −20·log₁₀ A at the tile-centre column (v1.0-style shortcut σ⁰ = DN² · 10^(cal_db/10), within about 0.1 dB)
- `dem_m`: `(2048, 2048)` `float32` Copernicus DEM GLO-30 (m)
- `worldcover`: `(2048, 2048)` `uint8` ESA WorldCover 10 m v200 (class 80 = permanent water)
- `gt_clean_rcs`: `(2048, 2048)` `float32` 4-date median VV σ⁰, used by reference metrics only
- `utm_bounds` (W, S, E, N, metres) and `wgs_bbox` (lon/lat min/max): `(4,)` `float64`

**Sites:**

| Site ID | Name | Incidence ASC / DESC | Open water |
|---|---|---:|---:|
| `SG_TUAS_WESTERN_STRAIT` | Tuas Mega Port & Western Johor Strait | 41.57° / 41.06° | 66.3% |
| `SG_SUNGEI_BULOH_KRANJI` | Sungei Buloh Mangroves & Kranji Estuary | 42.36° / 40.75° | 8.3% |
| `SG_JURONG_SOUTHERN_ISLANDS` | Jurong Petrochemical Island & Sisters Fairway | 42.63° / 39.83° | 65.8% |
| `SG_BUKIT_TIMAH_CATCHMENT` | Bukit Timah Relief & Central Catchment Reservoirs | 43.39° / 39.51° | 14.0% |
| `SG_MARINA_ANCHORAGE` | Singapore Marina Barrage & Eastern Anchorage | 43.72° / 38.63° | 80.1% |
| `MY_KOTA_TINGGI_JOHOR` | Lower Johor River Floodplain, Kota Tinggi District | 44.41° / 38.89° | 13.0% |
| `SG_CHANGI_TEKONG_CHANNEL` | Changi East, Pulau Tekong & Johor River Mouth | 44.64° / 38.09° | 39.8% |
| `ID_BATAM_PHILLIP_CHANNEL` | Batam North Coast & Eastern Singapore Strait | 44.69° / 37.30° | 68.0% |

Incidence angles are read at each tile centre from the ESA geolocation grid in the product annotation. Exact bounds are in [`tiles_v2.json`](tiles_v2.json) and [`DATASET_README.txt`](DATASET_README.txt).

**Split.** 12 standard tasks (6 ASC + 6 DESC, 2 per pass per workflow, every site has at least one) and 36 stressed tasks (18 ASC + 18 DESC). Each stressed prompt contains one deliberate method trap, labelled in `intended_stressor` (9 stressor types, 4 tasks each; listed in [`DATASET_README.txt`](DATASET_README.txt)).

---

## Original Public Data Sources

1. **Sentinel-1 IW GRDH:** Copernicus Data Space Ecosystem (https://dataspace.copernicus.eu/) or Microsoft Planetary Computer STAC (`sentinel-1-grd`), using the scene IDs above and in [`downstream_manifests.json`](downstream_manifests.json).
2. **Copernicus DEM GLO-30:** `doi:10.5270/esa-c5d3d65`, or Planetary Computer (`cop-dem-glo-30`).
3. **ESA WorldCover 10 m v200:** `doi:10.5281/zenodo.7254221`, or Planetary Computer (`esa-worldcover`).
4. **Sen1Floods11:** https://github.com/cloudtostreet/Sen1Floods11 (chip IDs in [`downstream_manifests.json`](downstream_manifests.json)).
5. **OpenSARShip 2.0:** Li et al. (2017) / Huang et al. (2018), with the 4 Singapore Strait scene IDs in [`downstream_manifests.json`](downstream_manifests.json).

---

## Results

All evaluations are being rerun on v2.0 with the same models, decoding settings and seeds as v1.0, under an analysis plan fixed before the reruns started. The v2.0 results table will be added here when the reruns finish. The v1.0 results are superseded and are only available at the [`v1.0` tag](https://github.com/goldentrex/EquaSAR-48/tree/v1.0).

---

## Versions

- **v2.0 (current).** Rebuilt on 8 non-overlapping tiles. Incidence angles now come from the ESA product annotation. Per-column calibration LUTs were added, and prompts were corrected to fit each site. W3 ROIs are now open water, and the standard/stressed split is balanced across orbit pass and site. Details in [`CHANGELOG.md`](CHANGELOG.md).
- **v1.0 (superseded).** Tag [`v1.0`](https://github.com/goldentrex/EquaSAR-48/tree/v1.0). Known problems: overlapping tiles (up to 43%), incidence angles with 9.7°/12.8° spread per pass and out of range order, W3 ROIs with little open water, site-mismatched prompt phrases, and a standard split that was all ascending and covered only 4 sites.

---

## Citation

```bibtex
@inproceedings{gaya2027physsar,
  author    = {Gaya, Victor and Dellaiera, Michael and Mouthaan, Koen},
  title     = {Physics Verification and Calibration for {LLM}-Generated {SAR} Workflows},
  booktitle = {Proc. IEEE International Geoscience and Remote Sensing Symposium (IGARSS)},
  year      = {2027}
}
```

## License

The benchmark prompts, schemas, manifests and derived site stacks are released under **CC-BY-4.0**. The underlying Sentinel-1, Copernicus DEM, ESA WorldCover, Sen1Floods11 and OpenSARShip 2.0 data remain under their original licenses.
