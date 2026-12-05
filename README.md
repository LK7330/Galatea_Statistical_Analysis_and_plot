# GALATEA Sediment Trap — Microplastic & Fiber Flux Analysis

## IMPORTANT NOTE
Raw Data are under NDA agreement. 

Analysis of microplastic and textile fiber sedimentation flux in the
Ionian Sea, collected with a moored sediment trap off the east coast of
Sicily (near Catania / Mount Etna). This repository contains the data
processing pipeline, statistical analyses, and figures produced for the
accompanying Master's thesis (*mémoire*).

## Site & mooring

| | |
|---|---|
| **Location** | Ionian Sea, east coast of Sicily (Catania area) |
| **Coordinates** | 37.5400° N, 15.3973° E |
| **Trap depth** | ~1950 m |
| **Deployment window** | 18 March 2025 – 28 March 2026 |
| **Trap sets** | First deployment: each collection bottle was split into two sub-bottles (`waterA` + `waterB`) to avoid rupture during freezing — recombined here as `combined_AB`. Second deployment (`mars2026`) used a single bottle per interval. |

## What this analyzes

For each collection bottle, the trap recovers settled particles that are:

- **counted and sorted by color** (fibers and fragments), used to compute
  **flux** (particles m⁻² day⁻¹ = count / (deployment days × trap opening
  area))
- **weighed** for particulate organic matter content
- **sub-sampled and identified by FTIR** (polymer type: natural, semi-synthetic,
  synthetic), used to estimate microplastic flux and polymer composition

These are then compared against environmental covariates downloaded for
the same period and location:

- **Chlorophyll-a** (Copernicus Marine Service, CMEMS) — surface
  phytoplankton proxy
- **Wind speed, gusts, precipitation** (Open-Meteo / ERA5 reanalysis)
- **Bottom currents** at 1950 m and 1900 m (CMEMS Mediterranean Physics
  Reanalysis / near-real-time)
- **Sea Level Anomaly** (CMEMS altimetry, NRT) — mesoscale eddy proxy
- **Mixed Layer Depth** (CMEMS) — used with Chl-a as a Mixed Layer Pump proxy

## Methodology

- Non-parametric statistics throughout (Shapiro-Wilk confirms non-normal
  distributions): **Spearman** correlation, **Mann-Whitney U** (2-group
  comparisons), **Kruskal-Wallis** with Bonferroni-corrected post-hoc
  pairwise Mann-Whitney (3+ groups).
- **Chi-square test of independence** for polymer composition, with rare
  categories (<5%) regrouped into "Other" to satisfy minimum expected
  cell-count assumptions.
- **PCA** (StandardScaler + 2 components) on per-bottle polymer
  composition (% of each polymer), to visualize whether composition
  shifts between bloom and summer months.
- **Lagged correlation analysis** (0–60 days) between surface Chl-a and
  flux at depth, to account for particle sinking time — the optimal lag
  (~40 days) is used for all subsequent Chl-a– and MLD-based comparisons.
- **Seasonal comparison** uses three 4-month groups (**Feb–May**,
  **Jun–Sep**, **Oct–Jan**) rather than calendar seasons: this split gives
  both a significant global test and significant post-hoc pairwise
  differences, unlike a 2-month-only or standard meteorological-season
  split.
- All final figures use English labels, no title, no gridlines, and
  **no linear regression line on Spearman-correlation scatterplots**
  (a straight-line fit is not consistent with a rank-based, monotonic
  correlation test).

## Key findings

- **Fiber flux correlates positively with particulate organic matter
  flux** across all samples (Spearman ρ = +0.586, p < 0.001).
- **Total fiber flux correlates with microplastic flux** (Spearman
  ρ = +0.486, p < 0.01).
- **Chl-a correlates with particulate matter / fiber flux at an optimal
  lag of ~40 days**, consistent with marine-snow sinking velocities
  reported in the literature (implied settling speed ≈ 50 m/day).
- **Fiber flux differs significantly across the three 4-month periods**
  (Kruskal-Wallis, p < 0.01), with post-hoc pairwise differences between
  Feb–May and both other periods.
- **Polymer composition differs significantly across the three periods**
  (Chi-square, p < 0.0001).
- Wind, precipitation, and bottom-current speed show **no significant
  correlation** with flux over the full deployment; a sharp fiber-flux
  peak in September–October 2025 remains statistically unexplained by
  any single tested variable, though current-direction and canyon
  proximity arguments are discussed as a plausible (not proven) physical
  narrative.
- Sea Level Anomaly and the Mixed Layer Pump proxy show **no significant
  correlation** with flux over the full period.

## Repository structure

```
.
├── GALATEA_analysis_clean.ipynb   # Main analysis notebook (run top to bottom)
├── data/
│   ├── GALATEA_sediment_trap_counts.xlsx   # Raw fiber/fragment counts per bottle
│   └── Galatea_Sediment_Trap_FTIR.xlsx     # Raw FTIR polymer identification
├── output/
│   ├── GALATEA_clean_counts.xlsx  # Cleaned, merged counts dataset (exported by the notebook)
│   ├── GALATEA_clean_FTIR.xlsx    # Cleaned FTIR dataset (exported by the notebook)
│   └── figures/                   # All final PNG figures (dpi=150)
└── README.md
```

> Adjust paths above to match your actual folder layout — the notebook
> currently expects the raw `.xlsx` files under a `DATASET_PATH` on
> Google Drive (`/content/drive/MyDrive/ocean/`) since it is designed to
> run in Google Colab.

## Requirements

- Python 3.10+
- `pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn`, `scikit-learn`, `openpyxl`
- `copernicusmarine` (free account at [marine.copernicus.eu](https://marine.copernicus.eu)) for Chl-a, currents, SLA, and MLD
- `openmeteo-requests`, `requests-cache`, `retry-requests` for wind/precipitation (no account needed)

## Usage

1. Open `GALATEA_analysis_clean.ipynb` in Google Colab (or Jupyter, after
   adjusting the Drive-mount cell to a local path).
2. Place the two raw `.xlsx` files at the path set in `DATASET_PATH`.
3. Run all cells top to bottom — each section builds on dataframes
   created earlier (`df_ts`, `df_ftir_final`, `df_main`, ...), so order
   matters.
4. The `copernicusmarine.login()` step (first environmental-data section)
   will prompt for your free CMEMS credentials once per session.
5. Figures are saved as PNGs in the working directory; cleaned datasets
   are exported to `DATASET_PATH` at the end of the notebook.

## Notes

This repository accompanies an ongoing Master's thesis; interpretations
of ambiguous or non-significant results (e.g. the September–October 2025
flux peak) are intentionally reported with hedged language rather than
as confirmed mechanisms, pending further analysis and supervisor review.
