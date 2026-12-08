<!-- {% raw %} -->
# recipe_broader_extremes_PI

ESMValTool recipe that produced the figures for experiment **cm3-run-27-07-2026-PI-control**. [Back to the figures](../recipe_broader_extremes_PI.md).

These figures were made by running ESMValTool outside mkfigs; mkfigs only collected and published them.

| | |
|---|---|
| Recipe | `cm3/broader/recipe_broader_extremes_PI.yml` |
| Run | ESMValTool Studio block *CM3 · PI control* (PI control · December campaign) |
| Run started | 2026-12-04 09:18 UTC |
| ESMValTool exit status | 0 (passed) |
| Run directory (Gadi) | `/g/data/zv30/esmvaltool-results/studio-92f75cd8c9d1bb6e/items/11/output/recipe_20261204_091845` |
| Plots | 11 |
| ESMValCore | 2.15.0 |
| ESMValTool | 2.15.0 |
| access_moppy | 1.8.5 |

> Experiment: cm3-run-27-07-2026-PI-control. Existing December campaign outputs. Shared comparison jobs are labelled and linked into each participating experiment; their figures may include the other experiments. These links do not represent additional computation. Passed means ESMValTool exited with code 0; it does not establish scientific correctness. Supplementary corrected plots remain in the separate history entry.

**Provenance:** [recipe_broader_extremes_PI_provenance.zip](../../../../assets/experiments/cm3-run-27-07-2026-PI-control/recipe_broader_extremes_PI_provenance.zip) holds this run's filled recipe, ESMValTool's per-plot provenance (`*_provenance.xml`) and citations (`*_citation.bibtex`), its main log and the diagnostic source code.

## Diagnostic scripts

| Diagnostic | Script | sha256 |
|---|---|---|
| `extreme_events/main` | `runtime/esmvaltool/diag_scripts/extreme_events/extreme_events.R` | `dee1602160da` |

## Recipe

ESMValTool's resolved copy of the recipe (`*_filled.yml`), i.e. what actually ran.

```yaml
documentation:
  title: Extreme Events Indices
  description: "Calculate indices for monitoring changes in extremes based on daily\
    \ temperature\nand precipitation data. Producing Glecker and timeline plots of\
    \ this as\nshown in the IPCC_AR4 report\n ACCESS-CM3 PI control, 1986-2005. Native\
    \ temperature is at 1.5 m, whereas ERA-Interim is at 2 m; no height adjustment\
    \ is applied. The single-experiment evaluation omits the ensemble-relative Gleckler\
    \ score; all 11 requested ETCCDI index time series are retained."
  authors:
  - broetz_bjoern
  - sandstad_marit
  - mohr_christianwilhelm
  - arnone_enrico
  - vonhardenberg_jost
  maintainer:
  - sandstad_marit
  references:
  - zhang11wcc
  projects:
  - crescendo
  - c3s-magic
diagnostics:
  extreme_events:
    description: calculate extreme events
    variables:
      pr:
        mip: day
        preprocessor: common_grid
        timerange: 1986/2005
      tas:
        mip: day
        preprocessor: common_grid
        timerange: 1986/2005
      tasmax:
        mip: day
        preprocessor: common_grid
        timerange: 1986/2005
      tasmin:
        mip: day
        preprocessor: common_grid
        timerange: 1986/2005
    scripts:
      main:
        script: extreme_events/extreme_events.R
        reference_datasets:
        - ERA-Interim
        regrid_dataset: ERA-Interim
        mip_name: CMIP
        timeseries_idx:
        - sdiiETCCDI_yr
        - r95pETCCDI_yr
        - rx5dayETCCDI_yr
        - rx1dayETCCDI_yr
        - cddETCCDI_yr
        - fdETCCDI_yr
        - trETCCDI_yr
        - txnETCCDI_yr
        - txxETCCDI_yr
        - tnnETCCDI_yr
        - tnxETCCDI_yr
        gleckler_idx:
        - sdiiETCCDI_yr
        - r95pETCCDI_yr
        - rx5dayETCCDI_yr
        - rx1dayETCCDI_yr
        - cddETCCDI_yr
        - fdETCCDI_yr
        - trETCCDI_yr
        - txnETCCDI_yr
        - txxETCCDI_yr
        - tnnETCCDI_yr
        - tnxETCCDI_yr
        ts_plt: true
        glc_plt: false
        base_range:
        - 1986
        - 2005
        analysis_range:
        - 1986
        - 2005
preprocessors:
  common_grid:
    regrid:
      target_grid: 2x2
      scheme: linear
  default: {}
datasets:
- dataset: ACCESS-CM3
  exp: cm3-run-27-07-2026-PI-control
  ensemble: ''
  grid: um-native
  version: campaign-extended-v2
  project: native_cm3
  alias: ACCESS-CM3-PI
- dataset: ERA-Interim
  project: OBS6
  type: reanaly
  version: '1'
  tier: 3
```

<!-- {% endraw %} -->
