# Sierra Nevada Fire Danger Projections

Pipeline for applying the pyrome-fire eCDF fire danger model to MACA CMIP5
climate projections over the Sierra Nevada ecoregion (ID 5).

**Current predictor configuration** (from ROC analysis):
- Forest: 3-day rolling mean VPD
- Non-forest: 17-day rolling mean VPD

Non-forest originally used GDD_15 (26-day sum) but switched to VPD to avoid
NA pixels at high-elevation cells where historical GDD_15 was always zero.

## Grid handling — MACA vs gridMET

MACA v2 metdata is bias-corrected to gridMET statistics at 1/24° CONUS, but
its coordinate variables sit on a grid whose cell centers are offset ~611 m
(~0.13 cell width) west of gridMET's. CFSv2 metdata and gridMET share their
grid exactly, so the gridMET-native quantile raster is used unchanged by
both the operational CFSv2 forecast pipeline and the MACA projection
pipeline (one canonical artifact).

`project_fire_danger.R` remaps MACA daily VPD onto the gridMET grid with
nearest-neighbor resampling before percentile binning. This preserves raw
MACA values (no bilinear blending) while absorbing the rigid ~0.13-cell
offset; the ~611 m sub-pixel registration uncertainty is inherent to the
MACA/gridMET grid mismatch. The offset is a long-standing property of
MACA v2 metdata, verified against both the aggregated and per-year
products on thredds.northwestknowledge.net and against a MACA download
from November 2023.

## Prerequisites

1. **gridMET historical data** at `$THREDDS_ROOT/gridmet/` (`vpd`; `tmmx`/`tmmn` only needed for legacy `GDD_15`)
2. **MACA v2 downloads** at `$THREDDS_ROOT/data/MACA/sien/forecasts/daily/`
   (120 files: 20 GCMs × 2 scenarios × 3 vars; only `vpd` is used by the current VPD-only pipeline — `tmmx`/`tmmn` are unused legacy downloads from the earlier `GDD_15` configuration)
3. **Ecoregion shapefile** at `data/us_eco_l3/us_eco_l3.shp`
4. **MTBS fire polygons** at `data/mtbs_polys_plus_cover_ecoregion.gpkg`
5. **LANDFIRE classified cover** at `data/classified_cover/ecoregion_5_classified.tif`

All commands run in the `wildfire-forecast` podman container. Rebuild after any
code changes: `podman build -t wildfire-forecast .`

`THREDDS_ROOT` is the local directory where bulk climate data files live —
gridMET historical NetCDFs, NPSWB historical NetCDFs, and MACA v2 projection
inputs/outputs. These datasets total ~150 GB for this pipeline alone, so the
directory typically sits on external or network storage. All scripts read
this env var and default to `/media/steve/THREDDS` if unset; override it (and
bind-mount the matching path into the container) to point at a different mount.

## Pipeline Steps

### 1. Generate quantile rasters (one-time, ~10 min)

Produces historical percentile breakpoints from gridMET for binning projected
values. Uses `round(1)` → `subst(0, NA)` → dedup preprocessing to match the
eCDF training path.

```bash
podman run --rm \
  -v $(pwd)/data:/app/data \
  -v "${THREDDS_ROOT:-/media/steve/THREDDS}:${THREDDS_ROOT:-/media/steve/THREDDS}" \
  -e THREDDS_ROOT="${THREDDS_ROOT:-/media/steve/THREDDS}" \
  wildfire-forecast Rscript src/retrospective/05_quantiles/save_quantiles_sierra_nevada.R
```

Outputs:
- `data/ecdf/5-sierra_nevada-forest/5-sierra_nevada-forest-3-VPD-quants.nc`
- `data/ecdf/5-sierra_nevada-non_forest/5-sierra_nevada-non_forest-17-VPD-quants.nc`

### 2. Generate eCDF models (one-time, ~5 min)

The forest eCDF already exists. Generate the non-forest VPD eCDF:

```bash
podman run --rm \
  -v $(pwd)/data:/app/data \
  wildfire-forecast Rscript src/retrospective/04_model_generation/generate_ecdf_sierra_nevada_nonforest_vpd.R
```

Outputs:
- `data/ecdf/5-sierra_nevada-non_forest/5-sierra_nevada-non_forest-17-VPD-ecdf.RDS`

### 3. Precompute rolled MACA variables (~30-60 min for all 40 combos)

Uses CDO to compute rolling means/sums on raw MACA downloads. Output files are
~600 MB each, compressed.

```bash
bash src/projections/precompute_rolled_vpd.sh
```

Per GCM/scenario, produces (in `$THREDDS_ROOT/data/MACA/sien/forecasts/daily/`):
- `vpd_rolled_3_<MODEL>_<SCENARIO>_2006-2099_daily_sien.nc` (forest)
- `vpd_rolled_17_<MODEL>_<SCENARIO>_2006-2099_daily_sien.nc` (non-forest)
- `gdd15_rolled_26_<MODEL>_<SCENARIO>_2006-2099_daily_sien.nc` (legacy, can ignore)

### 4. Run fire danger projections (~4 h per GCM/scenario, parallelize)

For a single GCM/scenario:

```bash
podman run --rm \
  -v $(pwd)/data:/app/data \
  -v "${THREDDS_ROOT:-/media/steve/THREDDS}:${THREDDS_ROOT:-/media/steve/THREDDS}" \
  -e THREDDS_ROOT="${THREDDS_ROOT:-/media/steve/THREDDS}" \
  wildfire-forecast Rscript src/projections/project_fire_danger.R BNU-ESM rcp45
```

For all 40 combos with 4-way parallelism (safe default on a 128 GB box):

```bash
bash src/projections/run_projections.sh --parallel 4
```

Outputs per year (in `$THREDDS_ROOT/data/MACA/sien/projections/<MODEL>/<SCENARIO>/`):
- `<YEAR>_fire_danger_forest.nc` — daily forest fire danger (4km NetCDF, ~1 MB)
- `<YEAR>_fire_danger_non_forest.nc` — daily non-forest fire danger (4km NetCDF, ~1 MB)

Scripts skip years where output files already exist — safe to stop and resume.

### 5. Compute days-above-threshold summaries (per GCM/scenario/year)

Counts the number of days per year exceeding four fire danger thresholds
(`0.50`, `0.75`, `0.90`, `0.95`) at 4km resolution, keeping forest and
non-forest separate (30m resampling and cover-mask combination are deferred to
the ensemble step):

```bash
podman run --rm \
  -v $(pwd)/data:/app/data \
  -v "${THREDDS_ROOT:-/media/steve/THREDDS}:${THREDDS_ROOT:-/media/steve/THREDDS}" \
  -e THREDDS_ROOT="${THREDDS_ROOT:-/media/steve/THREDDS}" \
  wildfire-forecast Rscript src/projections/compute_thresholds.R BNU-ESM rcp45
```

Optional year range: `... compute_thresholds.R BNU-ESM rcp45 2050 2099`

Or run across all 40 GCM/scenario combinations:

```bash
bash src/projections/run_thresholds.sh --parallel 4
```

Outputs per year (in `$THREDDS_ROOT/data/MACA/sien/projections/<MODEL>/<SCENARIO>/`):
- `<YEAR>_days_above_thresholds_forest.nc` — 4km NetCDF with 4 variables (`days_above_50`, `days_above_75`, `days_above_90`, `days_above_95`)
- `<YEAR>_days_above_thresholds_non_forest.nc` — 4km NetCDF with the same 4 variables

### 6. Compute multi-GCM period ensembles and 30m combined rasters

Aggregates per-year 4km day counts into three multi-decadal periods and across
all 20 GCMs using CDO (`compute_period_ensemble.sh`), then resamples to 30m
(nearest-neighbor) and combines forest/non-forest using the LANDFIRE classified
cover mask (`ensemble_to_30m.R`):

```bash
# All scenarios (rcp45, rcp85) and periods (near_term, mid_century, end_century)
bash src/projections/run_ensembles.sh

# Or a single scenario:
bash src/projections/run_ensembles.sh rcp45

# Or a single scenario + period:
bash src/projections/compute_period_ensemble.sh rcp45 mid_century
```

**Time periods**:
- `near_term`: 2021–2040 (20 years)
- `mid_century`: 2041–2060 (20 years)
- `end_century`: 2070–2099 (30 years)

**Aggregation order**:
1. **Per-GCM period mean** (`cdo ensmean` across all years in the period for each GCM)
2. **Across-GCM ensemble statistics** (`mean`, `median`, `q25`, `q75` across the 20 GCM period means)
3. **30m cover-combined GeoTIFF** (nearest-neighbor resample of 4km forest and non-forest ensemble grids to 30m LANDFIRE grid, selecting forest or non-forest per pixel via `ecoregion_5_classified.tif`)

## Output Directory Structure

All projection inputs, intermediates, and final products live under
`$THREDDS_ROOT/data/MACA/sien/`:

```text
$THREDDS_ROOT/data/MACA/sien/
├── forecasts/
│   └── daily/
│       ├── vpd_<MODEL>_<SCENARIO>_2006-2099_daily_sien.nc               # Raw MACA v2 daily VPD (4km, used by pipeline)
│       ├── {tmmx,tmmn}_<MODEL>_<SCENARIO>_2006-2099_daily_sien.nc       # Raw MACA v2 daily Tmax/Tmin (legacy, unused)
│       ├── vpd_rolled_3_<MODEL>_<SCENARIO>_2006-2099_daily_sien.nc      # 3-day rolling mean VPD (forest predictor)
│       └── vpd_rolled_17_<MODEL>_<SCENARIO>_2006-2099_daily_sien.nc     # 17-day rolling mean VPD (non-forest predictor)
│
├── projections/
│   ├── <MODEL>_<SCENARIO>.log                                           # Step 4 run logs
│   ├── <MODEL>_<SCENARIO>_thresholds.log                                # Step 5 run logs
│   └── <MODEL>/                                                         # 20 CMIP5 GCMs (e.g., BNU-ESM, CCSM4, ...)
│       └── <SCENARIO>/                                                  # rcp45 or rcp85
│           ├── <YEAR>_fire_danger_forest.nc                             # Daily forest fire danger (0–1), 4km NetCDF
│           ├── <YEAR>_fire_danger_non_forest.nc                         # Daily non-forest fire danger (0–1), 4km NetCDF
│           ├── <YEAR>_days_above_thresholds_forest.nc                   # Annual days > threshold (forest), 4km NetCDF
│           └── <YEAR>_days_above_thresholds_non_forest.nc               # Annual days > threshold (non-forest), 4km NetCDF
│
└── ensemble_thresholds/
    ├── <SCENARIO>_run.log                                               # Step 6 ensemble run logs
    └── <SCENARIO>/                                                      # rcp45 or rcp85
        ├── 4km/
        │   ├── <PERIOD>_ens_<STAT>_forest.nc                            # 4km across-GCM period-mean days > threshold (forest)
        │   └── <PERIOD>_ens_<STAT>_non_forest.nc                        # 4km across-GCM period-mean days > threshold (non-forest)
        └── <PERIOD>_ensemble_<STAT>_days_above_thresholds.tif           # Final 30m cover-combined GeoTIFF (4 bands)
```

### Guide to Output Products

| Product | Path Pattern | Resolution / Format | Contents |
| :--- | :--- | :--- | :--- |
| **Daily Fire Danger** | `projections/<MODEL>/<SCENARIO>/<YEAR>_fire_danger_{forest,non_forest}.nc` | 4km (1/24° gridMET grid), NetCDF | Daily eCDF fire danger values (`0`–`1`), one layer per day of `<YEAR>`, separate files for forest (`fire_danger_forest`) and non-forest (`fire_danger_non_forest`). |
| **Annual Days Above Threshold (per GCM)** | `projections/<MODEL>/<SCENARIO>/<YEAR>_days_above_thresholds_{forest,non_forest}.nc` | 4km, NetCDF | Count of days in `<YEAR>` exceeding fire danger thresholds. Four CF variables: `days_above_50` (>0.50), `days_above_75` (>0.75), `days_above_90` (>0.90), `days_above_95` (>0.95). |
| **4km Period Ensemble Stats** | `ensemble_thresholds/<SCENARIO>/4km/<PERIOD>_ens_<STAT>_{forest,non_forest}.nc` | 4km, NetCDF | Mean annual days above threshold over `<PERIOD>` (`near_term`, `mid_century`, `end_century`), summarized across all 20 GCMs by `<STAT>` (`mean`, `median`, `q25`, `q75`). Same 4 variables (`days_above_50/75/90/95`). |
| **30m Cover-Combined Ensemble Maps** *(primary shareable product)* | `ensemble_thresholds/<SCENARIO>/<PERIOD>_ensemble_<STAT>_days_above_thresholds.tif` | 30m (LANDFIRE grid), Cloud-friendly tiled DEFLATE GeoTIFF (`FLT4S`) | Final map combining forest and non-forest 4km ensemble stats via the 30m LANDFIRE cover mask. 4 bands named `<stat>_days_above_50`, `<stat>_days_above_75`, `<stat>_days_above_90`, `<stat>_days_above_95` (e.g., `median_days_above_90` = ensemble median of average annual days with fire danger > 0.90). |

**Interpreting values**:
- **Predictors**: Derived solely from MACA v2 daily Vapor Pressure Deficit (VPD) — **3-day rolling mean VPD** for forest pixels and **17-day rolling mean VPD** for non-forest pixels.
- **Fire danger (`0`–`1`)**: Empirical CDF value representing the historical probability/rank of fire occurrence given the pixel's rolled-VPD percentile (trained on gridMET + MTBS fire history).
- **Days above threshold (`50`, `75`, `90`, `95`)**: Average number of days per year exceeding fire danger `0.50`, `0.75`, `0.90`, or `0.95`.
- **Ensemble statistics (`mean`, `median`, `q25`, `q75`)**: Summary across the 20 CMIP5 GCMs of each model's period-average annual day count. `q25` and `q75` give the interquartile range (inter-model spread).

## Resource Requirements

- **RAM**: ~9 GB RSS per process (measured on Sierra Nevada ecoregion after
  the nearest-neighbor MACA→gridMET remap was added). Safe ceiling on a
  128 GB box is ~10 parallel; the older "~3-6 GB, 16 parallel" figure in
  prior revisions of this doc was pre-remap and no longer applies.
  `--parallel 4` uses ~36 GB and leaves headroom for other work.
- **CPU**: 1 core per process
- **Disk**: ~150 GB total (raw MACA + rolled + projections + thresholds)
- **Wall time**: ~4 h per GCM/scenario × 40 combos ÷ N parallel workers.
  `--parallel 4` → ~1.7 days; `--parallel 10` → ~16 h. Parallelism can be
  raised mid-run — the skip logic preserves completed years, so the worst
  case on restart is losing each worker's in-flight year (~2.5 min each).

## Monitoring Running Jobs

```bash
# Check running containers
podman ps

# Check specific container logs
podman logs --tail 20 <CONTAINER_ID>

# Check downloaded output files
ls -lh $THREDDS_ROOT/data/MACA/sien/projections/<MODEL>/<SCENARIO>/
```

## Stopping and Resuming

Kill containers with `podman stop <ID>`. The skip logic in both
`project_fire_danger.R` and `compute_thresholds.R` will pick up where it left
off on the next run — any fully-written output file is considered done.
