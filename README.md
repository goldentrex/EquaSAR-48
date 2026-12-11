# EquaSAR-48: Benchmark Prompts, Dataset Manifests, and Typed Operator Schemas

Official benchmark specification for:

> **Physics Verification and Calibration for LLM-Generated SAR Workflows**  
> Victor Gaya, Michael Dellaiera, and Koen Mouthaan  
> *Microwave Laboratory, Department of Electrical and Computer Engineering, National University of Singapore*  
> Submitted to IEEE IGARSS 2027

This repository releases the complete **EquaSAR-48** benchmark prompts, public Sentinel-1 / Sen1Floods11 / OpenSARShip 2.0 dataset manifests, typed GRD/SLC operator JSON schemas, verifier threshold specification, and evaluated LLM configurations. *(The PhysSAR verifier and agent implementation source code remains private pending institutional clearance.)*

![EquaSAR-48 Study Sites and Sentinel-1 VV Backscatter Thumbnails](assets/equasar48_sites_overview.png)
*Geographic footprints of the 8 EquaSAR-48 tropical Sentinel-1 IW GRDH master stacks (`20.48 × 20.48 km`, 10 m spacing) across Singapore, Johor (Malaysia), and Batam (Indonesia), paired with their calibrated VV monsoon ascending backscatter imagery.*

---

## Repository Contents

| File | Description |
|---|---|
| [`equasar48_prompts.json`](equasar48_prompts.json) | All **48 EquaSAR tasks** across 8 tropical coastal/inland Singapore–Johor–Batam sites and 3 SAR workflows (`W1` calibration/despeckling, `W2` monsoon inundation, `W3` coastal maritime CFAR): 12 standard prompts + 36 stressed prompts, with exact Sentinel-1 IW GRDH scene IDs, WGS84/UTM bounds, and scene metadata. |
| [`system_prompts.json`](system_prompts.json) | Exact `Zero-Shot`/`Exec-ReAct` and `Physics-Prompt` system prompts plus the user prompt template shared across all 7 evaluated LLM backbones. |
| [`operator_schema.json`](operator_schema.json) | Complete JSON Schema for `PipelineDAG`, the 6 GRD operators, 3 complex-only SLC operators (invalid on GRD), and canonical GRD operator ordering. |
| [`downstream_manifests.json`](downstream_manifests.json) | Exact public dataset splits for downstream validation: **Sen1Floods11** (10-chip dev split rule + 25 held-out test chip IDs), **OpenSARShip 2.0 Singapore Strait** (4 Sentinel-1 GRDH scenes, 431 AIS references, 1,097 km²), and the **2.58M-cell known-empty Weibull(2,1)** CFAR simulation specification. |
| [`verifier_and_models_spec.json`](verifier_and_models_spec.json) | Exact baseline and dev-calibrated verifier thresholds (Table I), dev/OOS synthetic sharp-step & heavy-tailed clutter simulation parameters/seeds, and exact model IDs / decoding settings for all 7 LLM backbones. |

---

## Preprocessed Dataset Download (Google Drive)

All **8 EquaSAR-48 tropical site stacks** (`2048 × 2048` at 10 m UTM spacing, ~479 MB total — derived from open Copernicus Sentinel-1 IW GRDH, Copernicus DEM GLO-30, and ESA WorldCover 10 m v200) are hosted publicly on Google Drive:

- **Google Drive folder:** https://drive.google.com/drive/folders/1qW7HwVs2cUrpBzCYRzMVY9S3LzBW5Rnn

Each `<SITE>.npz` archive contains:
- `dn_vv_{asc,desc}_{dry,monsoon}` & `dn_vh_{asc,desc}_{dry,monsoon}`: `(2048, 2048)` `uint16` Sentinel-1 GRDH digital numbers
- `cal_db_{asc,desc}_{dry,monsoon}`: scalar `float32` calibration constant (linear $\sigma^0 = \mathrm{DN}^2 \cdot 10^{\mathrm{cal\_db}/10}$)
- `dem_m`: `(2048, 2048)` `float32` Copernicus DEM GLO-30 elevation (m)
- `worldcover`: `(2048, 2048)` `uint8` ESA WorldCover 10 m v200 land-cover class map
- `utm_bounds`, `wgs_bbox`: `(4,)` `float64` spatial extents

---

## Original Public Data Sources

All imagery referenced in the manifests is publicly available:

1. **Sentinel-1 IW GRDH (EquaSAR-48 & Singapore Strait):** Copernicus Data Space Ecosystem (`https://dataspace.copernicus.eu/`) or Microsoft Planetary Computer STAC (`sentinel-1-grd`), matched by the exact `sentinel1_scene_id` strings in [`equasar48_prompts.json`](equasar48_prompts.json) and [`downstream_manifests.json`](downstream_manifests.json).
2. **Copernicus DEM GLO-30 (30 m DSM):** Copernicus Data Space Ecosystem (`doi:10.5270/esa-c5d3d65`) or Planetary Computer (`cop-dem-glo-30`).
3. **ESA WorldCover 10 m v200:** Zenodo (`doi:10.5281/zenodo.7254221`) or Planetary Computer (`esa-worldcover`).
4. **Sen1Floods11:** `https://github.com/cloudtostreet/Sen1Floods11` (exact chip IDs listed in [`downstream_manifests.json`](downstream_manifests.json)).
5. **OpenSARShip 2.0:** Li et al. (2017) / Huang et al. (2018), paired with the 4 Singapore Strait GRDH scene IDs in [`downstream_manifests.json`](downstream_manifests.json).

---

## Summary of 7-Backbone Results on EquaSAR-48

Joint $1024^2$ patch + $2048^2$ crop passes out of 48 (of 12 standard prompts):

| Arm | Qwen2.5-32B | Qwen3.8-27B | Hermes 4 70B | DeepSeek-R1 | Mistral-3.2-24B | Gemini 3.5 FL | Gemini 4 Hyd. |
|---|---:|---:|---:|---:|---:|---:|---:|
| Zero-Shot `[comp.]` | 9 (5) `[39]` | 8 (2) `[44]` | 1 (0) `[40]` | 9 (2) `[27]` | 4 (0) `[43]` | 27 (10) `[48]` | 20 (8) `[48]` |
| Exec-ReAct `[comp.]` | 9 (5) `[45]` | 8 (2) `[47]` | 1 (0) `[45]` | 12 (4) `[43]` | 4 (0) `[48]` | 27 (10) `[48]` | 20 (8) `[48]` |
| Physics-Prompt | 37 (11) | 41 (11) | 31 (11) | 29 (11) | 38 (11) | 43 (12) | 45 (12) |
| Base + Critic | 39 (11) | 38 (12) | 26 (8) | 23 (7) | 41 (12) | 40 (10) | 43 (11) |
| Rule-Repair | 45 (11) | 43 (11) | 40 (11) | 35 (9) | 43 (11) | 44 (12) | 47 (12) |
| Rule + clutter alt. | 45 (11) | 45 (12) | 41 (11) | 35 (9) | 45 (12) | 45 (12) | 47 (12) |
| PhysSAR repair | 45 (11) | 45 (12) | 40 (11) | 35 (11) | 45 (12) | 45 (12) | 47 (12) |
| **Topo-Rule + alt.** | **46 (12)** | **46 (12)** | **46 (12)** | **47 (12)** | **46 (12)** | **47 (12)** | **47 (12)** |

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

The benchmark prompts, schemas, and dataset manifests in this repository are released under the **CC-BY-4.0** license. Underlying Sentinel-1, Copernicus DEM, ESA WorldCover, Sen1Floods11, and OpenSARShip 2.0 datasets remain subject to their respective original licenses.
