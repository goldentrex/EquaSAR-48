# EquaSAR-48 v2.0 Changelog (Superseding v1.0)

## Summary of Fixes from v1.0 -> v2.0

1. **Zero-Overlap Non-Redundant Tiles (EPSG:32648, 20,480 m × 20,480 m):**
   - Replaced the 10 overlapping v1.0 tile pairs (up to 43.1% overlap between Bukit Timah/Marina and Jurong/Tuas, 31.2% Bukit Timah/Sungei Buloh) with 8 strictly disjoint tiles (0.0% pairwise overlap across all 28 pairs).
   - Verified every tile contains its named landmark: Marina Barrage, Bukit Timah Summit, Tuas Port, Jurong Island, Sungei Buloh, Pulau Tekong, Lower Johor River Floodplain, and Batam Centre.
   - Renamed `MY_KOTA_TINGGI_JOHOR` to *"Lower Johor River Floodplain, Kota Tinggi District"* (retaining its geographic bounds where it covers the lower Johor River floodplain and estuarine reach).
   - Shifted `ID_BATAM_PHILLIP_CHANNEL` north of the descending swath southern edge, eliminating the 19.86% zero/nodata corner present in v1.0 (`0.00%` nodata across all 8 sites and all 4 passes in v2.0).

2. **Exact ESA GRD Incidence Angles (Monotonically Ordered by Cross-Track Range):**
   - Replaced v1.0's synthetic/uncalibrated incidence angles (9.7° ASC spread, 12.8° DESC spread, out of range order) with exact tile-center incidence angles interpolated directly from the official ESA `<geolocationGridPointList>` inside each Sentinel-1A `annotation/iw-vv.xml`.
   - Verified physical spreads and strict near-to-far range ordering: **ASC 41.57°–44.69° (spread 3.12°)** and **DESC 37.30°–41.06° (spread 3.76°)**.

3. **Range-Dependent Per-Column $\sigma^0$ Calibration LUTs + Orientation Documentation:**
   - Added exact per-column ESA `<calibrationVectorList>` `sigmaNought` LUT vectors (`cal_sigma0_lut_{asc,desc}_{dry,monsoon}`, shape `(2048,)`, `float32`) to every `.npz` stack alongside tile-center scalar `cal_db_*` constants.
   - Documented CRS (`EPSG:32648`), north-up orientation (`row 0 = northern edge`, `col 0 = western edge`), and exact Sentinel-1A scene IDs per array.

4. **Site-Accurate Prompts, Open-Water W3 ROIs, and Explicit Stressor Labels:**
   - Re-selected workflow-specific `1024 × 1024` diagnostic ROIs so every W3 (maritime CFAR) ROI contains `>= 25%` ESA WorldCover class-80 open water (`26.1%–100.0%` across all 8 sites, vs. `0.4%–17.3%` on 5 sites in v1.0).
   - Fixed site-mismatched phrasing (e.g., Bukit Timah W3 now targets the Johor Strait along the northern edge; Kota Tinggi W3 targets the lower Johor River estuarine reach; removed "port superstructures" from Bukit Timah and "hilly terrain" from Jurong/Changi).
   - Preserved all deliberate SAR method stressors and tagged each explicitly in `intended_stressor` (`null` for standard tasks).

5. **Balanced Unconfounded Standard vs. Stressed Split:**
   - Replaced the confounded v1.0 split (12/12 ASC on 4/8 sites) with a balanced **12 standard (6 ASC + 6 DESC, 2 per pass per workflow, all 8 sites represented) / 36 stressed (18 ASC + 18 DESC)** split.
