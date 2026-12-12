EquaSAR-48 v2.0 — Preprocessed Sentinel-1 Site Stacks
=====================================================

Benchmark : EquaSAR-48 (48 tasks, 8 sites, 3 SAR workflows)
Version   : 2.0 (supersedes v1.0; see CHANGELOG.md)
Paper     : Physics Verification and Calibration for LLM-Generated SAR Workflows (IEEE IGARSS 2027)
Repository: https://github.com/goldentrex/EquaSAR-48
License   : CC-BY-4.0 for the derived stacks and prompts. Source data keep their own licenses
            (Copernicus Sentinel-1 and Copernicus DEM: Copernicus open licence;
             ESA WorldCover v200: CC-BY-4.0).

Folder contents
---------------
  <SITE_ID>.npz                8 site stacks (~478 MB total), listed below
  equasar48_prompts.json       Prompt file (v2.0): 48 tasks, geometry, ROIs, split, stressor labels
  DATASET_README.txt           This file
  v1.0_superseded/             The original v1.0 files. Kept for reference only; do not use them.

Grid and orientation
--------------------
  CRS          : EPSG:32648 (WGS 84 / UTM zone 48N)
  Tile size    : 20,480 m x 20,480 m, 2048 x 2048 pixels at 10 m
  Orientation  : north-up. Row 0 is the northern edge and column 0 is the western edge.
                 Pixel (r, c) has its centre at
                   E = west  + 10 * (c + 0.5)
                   N = north - 10 * (r + 0.5)
                 where (west, south, east, north) = utm_bounds.
  Overlap      : no two tiles overlap (0 of 28 pairs).
  Note         : Sentinel-1 GRD is ellipsoid-projected (warped from the product GCPs).
                 No radiometric terrain correction (RTC) or thermal-noise removal is applied.

Sentinel-1 scenes (all 8 sites share them)
------------------------------------------
  Key suffix      Scene ID                                                          Pass / date
  asc_dry         S1A_IW_GRDH_1SDV_20250925T112533_20250925T112558_061143_079F6C    ASC, 25 Sep 2025
  asc_monsoon     S1A_IW_GRDH_1SDV_20251230T112528_20251230T112553_062543_07D68E    ASC, 30 Dec 2025
  desc_dry        S1A_IW_GRDH_1SDV_20250926T224808_20250926T224833_061165_07A04B    DESC, 26 Sep 2025
  desc_monsoon    S1A_IW_GRDH_1SDV_20251231T224803_20251231T224828_062565_07D762    DESC, 31 Dec 2025

Arrays in each <SITE_ID>.npz
----------------------------
  dn_vv_<key>, dn_vh_<key>     (2048, 2048) uint16   GRD digital numbers for each scene <key> above
  cal_sigma0_lut_<key>         (2048,)      float32  Per-column sigmaNought LUT A(c)
  cal_db_<key>                 ()           float32  Scalar = -20*log10(A at the tile-centre column)
  dem_m                        (2048, 2048) float32  Copernicus DEM GLO-30 elevation (m), bilinear to 10 m
  worldcover                   (2048, 2048) uint8    ESA WorldCover 10 m v200 class (80 = permanent water)
  gt_clean_rcs                 (2048, 2048) float32  4-date median VV sigma0 (linear), 3x3 mean. Used by the
                                                     benchmark's reference metrics only.
  utm_bounds                   (4,)         float64  (west, south, east, north) in EPSG:32648, metres
  wgs_bbox                     (4,)         float64  (lon_min, lat_min, lon_max, lat_max) in WGS 84

Calibration
-----------
  Recommended (range-dependent):  sigma0(r, c) = ( DN(r, c) / A(c) )^2,  A = cal_sigma0_lut_<key>
  Scalar shortcut (v1.0 style):   sigma0(r, c) = DN(r, c)^2 * 10^(cal_db_<key> / 10)
  A(c) is interpolated from the ESA <calibrationVectorList> sigmaNought vector nearest to the
  tile-centre azimuth line, using the VV calibration annotation. The same LUT is applied to VH.
  Across a tile A varies by about 1% (about 0.1 dB), so the scalar is accurate to roughly 0.1 dB.

Sites
-----
  SITE_ID                     Name                                                UTM bounds (W, S, E, N)            Incidence ASC / DESC   Water
  SG_TUAS_WESTERN_STRAIT      Tuas Mega Port & Western Johor Strait               330520, 132000, 351000, 152480    41.57 / 41.06 deg      66.3%
  SG_SUNGEI_BULOH_KRANJI      Sungei Buloh Mangroves & Kranji Estuary             340520, 152500, 361000, 172980    42.36 / 40.75 deg       8.3%
  SG_JURONG_SOUTHERN_ISLANDS  Jurong Petrochemical Island & Sisters Fairway       351000, 126500, 371480, 146980    42.63 / 39.83 deg      65.8%
  SG_BUKIT_TIMAH_CATCHMENT    Bukit Timah Relief & Central Catchment Reservoirs   361000, 147000, 381480, 167480    43.39 / 39.51 deg      14.0%
  SG_MARINA_ANCHORAGE         Singapore Marina Barrage & Eastern Anchorage        371500, 126500, 391980, 146980    43.72 / 38.63 deg      80.1%
  MY_KOTA_TINGGI_JOHOR        Lower Johor River Floodplain, Kota Tinggi District  376000, 168000, 396480, 188480    44.41 / 38.89 deg      13.0%
  SG_CHANGI_TEKONG_CHANNEL    Changi East, Pulau Tekong & Johor River Mouth       385000, 147000, 405480, 167480    44.64 / 38.09 deg      39.8%
  ID_BATAM_PHILLIP_CHANNEL    Batam North Coast & Eastern Singapore Strait        392000, 118500, 412480, 138980    44.69 / 37.30 deg      68.0%

  Incidence angles are read at each tile centre from the ESA <geolocationGridPointList> in the
  product annotation (annotation/iw-vv.xml). Per pass they span 3.12 deg (ASC) and 3.76 deg (DESC)
  and increase monotonically with cross-track range.
  The site IDs MY_KOTA_TINGGI_JOHOR and ID_BATAM_PHILLIP_CHANNEL are kept from v1.0 for
  compatibility. Their display names changed.

Prompt file (equasar48_prompts.json)
------------------------------------
  48 tasks = 8 sites x 3 workflows (W1 calibration/despeckling, W2 monsoon inundation,
  W3 maritime CFAR) x 2 passes (ASC, DESC).
  Each task gives the scene ID, utm_bounds_m, region_bbox_wgs84, the incidence angle, the
  tile-centre cal_db, and a 1024 x 1024 diagnostic_roi (row_off, col_off, height, width) in the
  2048 grid. Every W3 ROI is at least 25% WorldCover open water (class 80).

  Split: 12 standard and 36 stressed.
    Standard: 6 ASC + 6 DESC, 2 per pass per workflow, at least 1 task per site.
    Stressed: 18 ASC + 18 DESC.

  Intended stressors. Stressed prompts contain a deliberate method trap. Each is labelled in
  "intended_stressor"; standard tasks have null. There are 4 tasks per stressor:
    W1  db_calibration_trap                 asks for a dB-ready product, inviting dB-domain filtering
    W1  wide_smoothing_boxcar_trap          asks for a wide smoothing filter, which blurs edges
    W1  impulsive_median_trap               asks for salt-and-pepper cleaning, inviting a median filter
    W2  db_threshold_shortcut_trap          asks for direct thresholding of VH in dB
    W2  terrain_relief_trap                 water mapping across relief, needing layover/shadow masking
    W2  insar_coherence_on_grd_trap         asks for coherence "if supported" on a GRD product
    W3  gaussian_cfar_trap                  asks for Gaussian two-parameter CFAR on sea clutter
    W3  db_and_c2_polarimetry_on_grd_trap   asks for dB CFAR plus C2 polarimetry "if complex phase is present"
    W3  bright_target_saturation_cfar_trap  very bright targets (>+30 dB) that bias uncensored CFAR

Sources
-------
  Sentinel-1 GRD : Copernicus, via Microsoft Planetary Computer (collection sentinel-1-grd)
  DEM            : Copernicus DEM GLO-30 (doi:10.5270/esa-c5d3d65), Planetary Computer cop-dem-glo-30
  Land cover     : ESA WorldCover 10 m v200 (doi:10.5281/zenodo.7254221), Planetary Computer esa-worldcover
