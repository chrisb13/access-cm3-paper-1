<!-- {% raw %} -->
# recipe_broader_radiation_budget_PD

ESMValTool recipe that produced the figures for experiment **cm3-run-27-07-2026-PD-control**. [Back to the figures](../recipe_broader_radiation_budget_PD.md).

These figures were made by running ESMValTool outside mkfigs; mkfigs only collected and published them.

| | |
|---|---|
| Recipe | `cm3/broader/recipe_broader_radiation_budget_PD.yml` |
| Run | ESMValTool Studio block *CM3 · PD control* (PD control · December campaign) |
| Run started | 2026-12-04 11:06 UTC |
| ESMValTool exit status | 0 (passed) |
| Run directory (Gadi) | `/g/data/zv30/esmvaltool-results/studio-6e1942970b0f12e6/items/14/output/recipe_20261204_110620` |
| Plots | 1 |
| ESMValCore | 2.15.0 |
| ESMValTool | 2.15.0 |
| access_moppy | 1.8.5 |

> Experiment: cm3-run-27-07-2026-PD-control. Existing December campaign outputs. Shared comparison jobs are labelled and linked into each participating experiment; their figures may include the other experiments. These links do not represent additional computation. Passed means ESMValTool exited with code 0; it does not establish scientific correctness. Supplementary corrected plots remain in the separate history entry.

**Provenance:** [recipe_broader_radiation_budget_PD_provenance.zip](../../../../assets/experiments/cm3-run-27-07-2026-PD-control/recipe_broader_radiation_budget_PD_provenance.zip) holds this run's filled recipe, ESMValTool's per-plot provenance (`*_provenance.xml`) and citations (`*_citation.bibtex`), its main log and the diagnostic source code.

## Diagnostic scripts

| Diagnostic | Script | sha256 |
|---|---|---|
| `single_value_radiation_budget/radiation_budget` | `custom/extra-diagnostics/radiation_budget/radiation_budget.py` | `3d7b91f5dc40` |
| `seasonal_radiation_budget/radiation_budget` | `runtime/esmvaltool/diag_scripts/radiation_budget/seasonal_radiation_budget.py` | `a4e8edd89826` |

## Recipe

ESMValTool's resolved copy of the recipe (`*_filled.yml`), i.e. what actually ran.

```yaml
documentation:
  title: Radiation Budget
  description: This diagnostic analyses the radiation budget by separating top-of-atmosphere
    fluxes into clear-sky and cloud forcing components, and surface fluxes into downwelling
    and upwelling components. Model predictions are compared against three observational
    estimates, one of which (Stephens et al. 2012) includes uncertainty estimates.
    When the black error bars overlap the zero line, the model is consistent with
    observations according to Stephens et al. (2012). ACCESS-CM3 PD control model
    years 2001-2005, preserving experiment identity. CMIP6 rsns/rlns (derived from
    validated down/up surface fluxes) replace the template rss/rls names. TOA reference
    uses CERES-EBAF Ed4.2, 2001-2005.
  authors:
  - lillis_jon
  - hogan_emma
  maintainer:
  - lillis_jon
  - hogan_emma
preprocessors:
  single_value:
    climate_statistics:
      operator: mean
      period: full
    area_statistics:
      operator: mean
  seasonal:
    climate_statistics:
      operator: mean
      period: seasonal
      seasons:
      - DJF
      - MAM
      - JJA
      - SON
    area_statistics:
      operator: mean
  default: {}
diagnostics:
  single_value_radiation_budget:
    description: Radiation budget.
    variables:
      rsdt:
        mip: Amon
        preprocessor: single_value
        exp: cm3-run-27-07-2026-PD-control
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        alias: ACCESS-CM3-PD
        timerange: 2001/2005
        additional_datasets:
        - dataset: ACCESS-CM3
      rsut:
        mip: Amon
        preprocessor: single_value
        timerange: 2001/2005
        additional_datasets:
        - dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PD-control
          ensemble: ''
          grid: um-native
          version: campaign-extended-v2
          project: native_cm3
          alias: ACCESS-CM3-PD
        - dataset: CERES-EBAF
          project: OBS
          type: sat
          version: Ed4.2
          tier: 2
      rsutcs:
        mip: Amon
        preprocessor: single_value
        timerange: 2001/2005
        additional_datasets:
        - dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PD-control
          ensemble: ''
          grid: um-native
          version: campaign-extended-v2
          project: native_cm3
          alias: ACCESS-CM3-PD
        - dataset: CERES-EBAF
          project: OBS
          type: sat
          version: Ed4.2
          tier: 2
      rsds:
        mip: Amon
        preprocessor: single_value
        exp: cm3-run-27-07-2026-PD-control
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        alias: ACCESS-CM3-PD
        timerange: 2001/2005
        additional_datasets:
        - dataset: ACCESS-CM3
      rlut:
        mip: Amon
        preprocessor: single_value
        timerange: 2001/2005
        additional_datasets:
        - dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PD-control
          ensemble: ''
          grid: um-native
          version: campaign-extended-v2
          project: native_cm3
          alias: ACCESS-CM3-PD
        - dataset: CERES-EBAF
          project: OBS
          type: sat
          version: Ed4.2
          tier: 2
      rlutcs:
        mip: Amon
        preprocessor: single_value
        timerange: 2001/2005
        additional_datasets:
        - dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PD-control
          ensemble: ''
          grid: um-native
          version: campaign-extended-v2
          project: native_cm3
          alias: ACCESS-CM3-PD
        - dataset: CERES-EBAF
          project: OBS
          type: sat
          version: Ed4.2
          tier: 2
      rlds:
        mip: Amon
        preprocessor: single_value
        exp: cm3-run-27-07-2026-PD-control
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        alias: ACCESS-CM3-PD
        timerange: 2001/2005
        additional_datasets:
        - dataset: ACCESS-CM3
      hfss:
        mip: Amon
        preprocessor: single_value
        exp: cm3-run-27-07-2026-PD-control
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        alias: ACCESS-CM3-PD
        timerange: 2001/2005
        additional_datasets:
        - dataset: ACCESS-CM3
      hfls:
        mip: Amon
        preprocessor: single_value
        exp: cm3-run-27-07-2026-PD-control
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        alias: ACCESS-CM3-PD
        timerange: 2001/2005
        additional_datasets:
        - dataset: ACCESS-CM3
      rsns:
        mip: Amon
        preprocessor: single_value
        derive: true
        exp: cm3-run-27-07-2026-PD-control
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        alias: ACCESS-CM3-PD
        timerange: 2001/2005
        additional_datasets:
        - dataset: ACCESS-CM3
      rlns:
        mip: Amon
        preprocessor: single_value
        derive: true
        exp: cm3-run-27-07-2026-PD-control
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        alias: ACCESS-CM3-PD
        timerange: 2001/2005
        additional_datasets:
        - dataset: ACCESS-CM3
    scripts:
      radiation_budget:
        script: /scratch/iq82/rb5533/cm3-evaluation-20261204/extra-diagnostics/radiation_budget/radiation_budget.py
  seasonal_radiation_budget:
    description: Seasonal radiation budget.
    variables:
      rsdt:
        mip: Amon
        preprocessor: seasonal
        exp: cm3-run-27-07-2026-PD-control
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        alias: ACCESS-CM3-PD
        timerange: 2001/2005
      rsut:
        mip: Amon
        preprocessor: seasonal
        exp: cm3-run-27-07-2026-PD-control
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        alias: ACCESS-CM3-PD
        timerange: 2001/2005
      rsutcs:
        mip: Amon
        preprocessor: seasonal
        exp: cm3-run-27-07-2026-PD-control
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        alias: ACCESS-CM3-PD
        timerange: 2001/2005
      rsds:
        mip: Amon
        preprocessor: seasonal
        exp: cm3-run-27-07-2026-PD-control
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        alias: ACCESS-CM3-PD
        timerange: 2001/2005
      rlut:
        mip: Amon
        preprocessor: seasonal
        exp: cm3-run-27-07-2026-PD-control
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        alias: ACCESS-CM3-PD
        timerange: 2001/2005
      rlutcs:
        mip: Amon
        preprocessor: seasonal
        exp: cm3-run-27-07-2026-PD-control
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        alias: ACCESS-CM3-PD
        timerange: 2001/2005
      rlds:
        mip: Amon
        preprocessor: seasonal
        exp: cm3-run-27-07-2026-PD-control
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        alias: ACCESS-CM3-PD
        timerange: 2001/2005
      hfss:
        mip: Amon
        preprocessor: seasonal
        exp: cm3-run-27-07-2026-PD-control
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        alias: ACCESS-CM3-PD
        timerange: 2001/2005
      hfls:
        mip: Amon
        preprocessor: seasonal
        exp: cm3-run-27-07-2026-PD-control
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        alias: ACCESS-CM3-PD
        timerange: 2001/2005
      rsns:
        mip: Amon
        preprocessor: seasonal
        derive: true
        exp: cm3-run-27-07-2026-PD-control
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        alias: ACCESS-CM3-PD
        timerange: 2001/2005
      rlns:
        mip: Amon
        preprocessor: seasonal
        derive: true
        exp: cm3-run-27-07-2026-PD-control
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        alias: ACCESS-CM3-PD
        timerange: 2001/2005
    scripts:
      radiation_budget:
        script: radiation_budget/seasonal_radiation_budget.py
    additional_datasets:
    - dataset: ACCESS-CM3
datasets: []
```

<!-- {% endraw %} -->
