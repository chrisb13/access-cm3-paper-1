<!-- {% raw %} -->
# recipe_broader_catchment_runoff_et_shared_comparison

ESMValTool recipe that produced the figures for experiment **cm3-run-27-07-2026-PD-control**. [Back to the figures](../recipe_broader_catchment_runoff_et_shared_comparison.md).

These figures were made by running ESMValTool outside mkfigs; mkfigs only collected and published them.

| | |
|---|---|
| Recipe | `cm3/broader/recipe_broader_catchment_runoff_et_shared_comparison.yml` |
| Run | ESMValTool Studio block *CM3 · PD control* (PD control · December campaign) |
| Run started | 2026-12-04 08:43 UTC |
| ESMValTool exit status | 0 (passed) |
| Run directory (Gadi) | `/g/data/zv30/esmvaltool-results/studio-6e1942970b0f12e6/items/10/output/recipe_20261204_084358` |
| Plots | 10 |
| ESMValCore | 2.15.0 |
| ESMValTool | 2.15.0 |
| access_moppy | 1.8.5 |

> Experiment: cm3-run-27-07-2026-PD-control. Existing December campaign outputs. Shared comparison jobs are labelled and linked into each participating experiment; their figures may include the other experiments. These links do not represent additional computation. Passed means ESMValTool exited with code 0; it does not establish scientific correctness. Supplementary corrected plots remain in the separate history entry.

**Provenance:** [recipe_broader_catchment_runoff_et_shared_comparison_provenance.zip](../../../../assets/experiments/cm3-run-27-07-2026-PD-control/recipe_broader_catchment_runoff_et_shared_comparison_provenance.zip) holds this run's filled recipe, ESMValTool's per-plot provenance (`*_provenance.xml`) and citations (`*_citation.bibtex`), its main log and the diagnostic source code.

## Diagnostic scripts

| Diagnostic | Script | sha256 |
|---|---|---|
| `catchment_analysis/catchment_analysis` | `runtime/esmvaltool/diag_scripts/runoff_et/catchment_analysis.py` | `f47b88c18330` |

## Recipe

ESMValTool's resolved copy of the recipe (`*_filled.yml`), i.e. what actually ran.

```yaml
documentation:
  title: Runoff and Evapotranspiration Diagnostics
  description: "Recipe for plotting runoff and ET diagnostics. The diagnostics calculates\n\
    water balance components for different catchments and compares the results\nagainst\
    \ observations. Currently, the required catchment mask needs to be\ndownloaded\
    \ manually at https://doi.org/10.5281/zenodo.2025776 and saved in\nthe auxiliary_data_dir\
    \ defined in configuration.\n ACCESS-CM3 PD and PI control model years 1986-2005;\
    \ controls are not historical-forcing runs. The supplied climatological catchment\
    \ references are retained."
  authors:
  - hagemann_stefan
  - loew_alexander
  - stacke_tobias
  maintainer:
  - righi_mattia
  references:
  - duemenil00mpimr
  - hagemann13james
  - weedon14wrr
  projects:
  - embrace
  - crescendo
diagnostics:
  catchment_analysis:
    description: EMBRACE runoff and land surface evaporation diagnostic
    variables:
      evspsbl:
        mip: Amon
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        timerange: 1986/2005
      mrro:
        mip: Lmon
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        timerange: 1986/2005
      pr:
        mip: Amon
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        timerange: 1986/2005
    scripts:
      catchment_analysis:
        script: runoff_et/catchment_analysis.py
        catchmentmask: catchmentmask_v1.nc
datasets:
- dataset: ACCESS-CM3
  exp: cm3-run-27-07-2026-PD-control
  alias: ACCESS-CM3-PD
- dataset: ACCESS-CM3
  exp: cm3-run-27-07-2026-PI-control
  alias: ACCESS-CM3-PI
```

<!-- {% endraw %} -->
