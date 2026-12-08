<!-- {% raw %} -->
# recipe_broader_toa_radiation_cre_shared_comparison

ESMValTool recipe that produced the figures for experiment **cm3-run-27-07-2026-PD-control**. [Back to the figures](../recipe_broader_toa_radiation_cre_shared_comparison.md).

These figures were made by running ESMValTool outside mkfigs; mkfigs only collected and published them.

| | |
|---|---|
| Recipe | `cm3/broader/recipe_broader_toa_radiation_cre_shared_comparison.yml` |
| Run | ESMValTool Studio block *CM3 · PD control* (PD control · December campaign) |
| Run started | 2026-12-04 09:23 UTC |
| ESMValTool exit status | 0 (passed) |
| Run directory (Gadi) | `/g/data/zv30/esmvaltool-results/studio-6e1942970b0f12e6/items/17/output/recipe_20261204_092301` |
| Plots | 32 |
| ESMValCore | 2.15.0 |
| ESMValTool | 2.15.0 |
| access_moppy | 1.8.5 |

> Experiment: cm3-run-27-07-2026-PD-control. Existing December campaign outputs. Shared comparison jobs are labelled and linked into each participating experiment; their figures may include the other experiments. These links do not represent additional computation. Passed means ESMValTool exited with code 0; it does not establish scientific correctness. Supplementary corrected plots remain in the separate history entry.

**Provenance:** [recipe_broader_toa_radiation_cre_shared_comparison_provenance.zip](../../../../assets/experiments/cm3-run-27-07-2026-PD-control/recipe_broader_toa_radiation_cre_shared_comparison_provenance.zip) holds this run's filled recipe, ESMValTool's per-plot provenance (`*_provenance.xml`) and citations (`*_citation.bibtex`), its main log and the diagnostic source code.

## Diagnostic scripts

| Diagnostic | Script | sha256 |
|---|---|---|
| `map/plot` | `runtime/esmvaltool/diag_scripts/monitor/multi_datasets.py` | `0ae050d0c221` |
| `zonal/plot` | `runtime/esmvaltool/diag_scripts/monitor/multi_datasets.py` | `0ae050d0c221` |
| `annual/plot` | `runtime/esmvaltool/diag_scripts/monitor/multi_datasets.py` | `0ae050d0c221` |

## Recipe

ESMValTool's resolved copy of the recipe (`*_filled.yml`), i.e. what actually ran.

```yaml
documentation:
  title: ACCESS-CM3 PD/PI TOA radiation and cloud radiative effects
  description: Adapted ESMValTool monitor and model-evaluation diagnostics. PD/PI
    control model years retain their experiment identities; these are not transient
    historical simulations. Native near-surface air temperature is sampled at 1.5
    m. Net TOA flux and cloud radiative effects are explicitly derived from component
    fluxes; the inconsistent precomputed CERES rtnt product is not used.
  authors:
  - beucher_romain
  maintainer:
  - beucher_romain
preprocessors:
  map:
    climate_statistics:
      period: full
    regrid:
      target_grid: 2x2
      scheme:
        reference: esmf_regrid.schemes:ESMFAreaWeighted
  zonal:
    climate_statistics:
      period: full
    regrid:
      target_grid: 2x2
      scheme:
        reference: esmf_regrid.schemes:ESMFAreaWeighted
    zonal_statistics:
      operator: mean
  annual:
    area_statistics:
      operator: mean
    climate_statistics:
      period: month
  default: {}
diagnostics:
  map:
    description: ACCESS-CM3 PD/PI TOA radiation and cloud radiative effects map
    variables:
      rsdt:
        mip: Amon
        preprocessor: map
        timerange: 2001/2005
      rsut:
        mip: Amon
        preprocessor: map
        timerange: 2001/2005
      rlut:
        mip: Amon
        preprocessor: map
        timerange: 2001/2005
      rsutcs:
        mip: Amon
        preprocessor: map
        timerange: 2001/2005
      rlutcs:
        mip: Amon
        preprocessor: map
        timerange: 2001/2005
      rtnt:
        mip: Amon
        preprocessor: map
        derive: true
        force_derivation: true
        timerange: 2001/2005
      swcre:
        mip: Amon
        preprocessor: map
        derive: true
        force_derivation: true
        timerange: 2001/2005
      lwcre:
        mip: Amon
        preprocessor: map
        derive: true
        force_derivation: true
        timerange: 2001/2005
    scripts:
      plot:
        script: monitor/multi_datasets.py
        plot_folder: '{plot_dir}'
        plot_filename: '{plot_type}_{real_name}_{alias}_{mip}'
        group_variables_by: variable_group
        plots:
          map: {}
        facet_used_for_labels: alias
  zonal:
    description: ACCESS-CM3 PD/PI TOA radiation and cloud radiative effects zonal
    variables:
      rsdt:
        mip: Amon
        preprocessor: zonal
        timerange: 2001/2005
      rsut:
        mip: Amon
        preprocessor: zonal
        timerange: 2001/2005
      rlut:
        mip: Amon
        preprocessor: zonal
        timerange: 2001/2005
      rsutcs:
        mip: Amon
        preprocessor: zonal
        timerange: 2001/2005
      rlutcs:
        mip: Amon
        preprocessor: zonal
        timerange: 2001/2005
      rtnt:
        mip: Amon
        preprocessor: zonal
        derive: true
        force_derivation: true
        timerange: 2001/2005
      swcre:
        mip: Amon
        preprocessor: zonal
        derive: true
        force_derivation: true
        timerange: 2001/2005
      lwcre:
        mip: Amon
        preprocessor: zonal
        derive: true
        force_derivation: true
        timerange: 2001/2005
    scripts:
      plot:
        script: monitor/multi_datasets.py
        plot_folder: '{plot_dir}'
        plot_filename: '{plot_type}_{real_name}_{alias}_{mip}'
        group_variables_by: variable_group
        plots:
          variable_vs_lat: {}
        facet_used_for_labels: alias
  annual:
    description: ACCESS-CM3 PD/PI TOA radiation and cloud radiative effects annual
    variables:
      rsdt:
        mip: Amon
        preprocessor: annual
        timerange: 2001/2005
      rsut:
        mip: Amon
        preprocessor: annual
        timerange: 2001/2005
      rlut:
        mip: Amon
        preprocessor: annual
        timerange: 2001/2005
      rsutcs:
        mip: Amon
        preprocessor: annual
        timerange: 2001/2005
      rlutcs:
        mip: Amon
        preprocessor: annual
        timerange: 2001/2005
      rtnt:
        mip: Amon
        preprocessor: annual
        derive: true
        force_derivation: true
        timerange: 2001/2005
      swcre:
        mip: Amon
        preprocessor: annual
        derive: true
        force_derivation: true
        timerange: 2001/2005
      lwcre:
        mip: Amon
        preprocessor: annual
        derive: true
        force_derivation: true
        timerange: 2001/2005
    scripts:
      plot:
        script: monitor/multi_datasets.py
        plot_folder: '{plot_dir}'
        plot_filename: '{plot_type}_{real_name}_{alias}_{mip}'
        group_variables_by: variable_group
        plots:
          annual_cycle: {}
        facet_used_for_labels: alias
datasets:
- dataset: ACCESS-CM3
  exp: cm3-run-27-07-2026-PD-control
  ensemble: ''
  grid: um-native
  version: campaign-extended-v2
  project: native_cm3
  alias: ACCESS-CM3-PD
- dataset: ACCESS-CM3
  exp: cm3-run-27-07-2026-PI-control
  ensemble: ''
  grid: um-native
  version: campaign-extended-v2
  project: native_cm3
  alias: ACCESS-CM3-PI
- dataset: CERES-EBAF
  project: OBS
  type: sat
  version: Ed4.2
  tier: 2
  alias: CERES-EBAF
  reference_for_monitor_diags: true
```

<!-- {% endraw %} -->
