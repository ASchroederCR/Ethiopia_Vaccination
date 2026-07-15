# Ethiopia measles vaccination (MCV1) coverage analysis

Analysis of measles vaccination (MCV1) coverage among children age 12–23 months in Ethiopia, using the 2024–25 Ethiopia Demographic and Health Survey (EDHS).

## Contents

- [`ethiopia_measles_vaccination_report.qmd`](ethiopia_measles_vaccination_report.qmd) — the full Quarto report (see below)
- `LICENSE` — MIT license for the code/report content in this repo

## What's in the report

The report walks through the full analysis pipeline:

1. **Data loading** — parsing the raw DHS Children's Recode (KR) flat file (fixed-width `.DAT` with a Stata `.DCT` dictionary) and the GPS cluster shapefile.
2. **National and regional coverage** — survey-weighted direct estimates (accounting for the DHS cluster design and sampling weights), validated against the official EDHS Key Indicators Report. National MCV1 coverage is ~52%, ranging regionally from ~17% (Somali) to ~92% (Addis Ababa).
3. **Cluster-level mapping** — static and interactive maps of raw cluster-level coverage.
4. **Bayesian spatial smoothing** — a BYM2-style SPDE spatial model (fit in R-INLA) that substantially outperforms a non-spatial model, showing genuine spatial clustering (~100 km correlation range) beyond region and urban/rural effects.
5. **Prior sensitivity check** — confirms the spatial model's conclusions are robust across five different prior specifications.
6. **Population-weighted admin-2 (zone) estimates** — aggregates the smoothed spatial surface using WorldPop population grids and GADM zone boundaries, with uncertainty propagated via posterior sampling.
7. **Survey-weighted logistic regression** — identifies factors associated with vaccination status: facility delivery, maternal education, household wealth, and antenatal care visits are all associated with higher odds of vaccination, while substantial regional disparities persist after adjustment.

See the report's Discussion and limitations section for caveats on GPS displacement, administrative boundary mismatches (GADM's boundaries reflect Ethiopia's pre-2023 administrative structure), causal interpretation, and population weighting.

## Data access

This repository does **not** include the underlying DHS survey microdata. The 2024–25 EDHS Children's Recode and GPS cluster files are available only through registration and authorization from [The DHS Program](https://dhsprogram.com/), and their data use agreement restricts redistribution. To reproduce this analysis, you'll need to request access yourself and place the extracted files under a local (git-ignored) `MeasureDHS-20260715T125833Z-1-001/` folder matching the structure the report expects.

## Reproducing the report

The report also downloads GADM administrative boundaries and WorldPop/GPW population data on first render (cached locally afterward in a git-ignored `geodata_cache/` folder), and fits an R-INLA spatial model, so a full render can take several minutes. Required R packages: `tidyverse`, `sf`, `survey`, `broom`, `INLA`, `leaflet`, `rnaturalearth`, `geodata`, `terra`, `patchwork`, `scales`.
