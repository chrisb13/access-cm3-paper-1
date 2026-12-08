<!-- {% raw %} -->
# recipe_monthly_precipitation_shared_comparison

ESMValTool recipe that produced the figures for experiment **cm3-run-27-07-2026-PD-control**. [Back to the figures](../recipe_monthly_precipitation_shared_comparison.md).

These figures were made by running ESMValTool outside mkfigs; mkfigs only collected and published them.

| | |
|---|---|
| Recipe | `cm3/monthly/recipe_monthly_precipitation_shared_comparison.yml` |
| Run | ESMValTool Studio block *CM3 · PD control* (PD control · December campaign) |
| Run started | 2026-12-04 08:19 UTC |
| ESMValTool exit status | 0 (passed) |
| Run directory (Gadi) | `/g/data/zv30/esmvaltool-results/studio-6e1942970b0f12e6/items/18/output/recipe_20261204_081956` |
| Plots | 4 |
| ESMValCore | 2.15.0 |
| ESMValTool | 2.15.0 |
| access_moppy | 1.8.5 |

> Experiment: cm3-run-27-07-2026-PD-control. Existing December campaign outputs. Shared comparison jobs are labelled and linked into each participating experiment; their figures may include the other experiments. These links do not represent additional computation. Passed means ESMValTool exited with code 0; it does not establish scientific correctness. Supplementary corrected plots remain in the separate history entry.

**Provenance:** [recipe_monthly_precipitation_shared_comparison_provenance.zip](../../../../assets/experiments/cm3-run-27-07-2026-PD-control/recipe_monthly_precipitation_shared_comparison_provenance.zip) holds this run's filled recipe, ESMValTool's per-plot provenance (`*_provenance.xml`) and citations (`*_citation.bibtex`), its main log and the diagnostic source code.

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
  title: ACCESS-CM3 PD/PI monthly precipitation evaluation
  description: Adapted ESMValTool model_evaluation precipitation and monitor diagnostics;
    PD and PI model years 1986-2005 compared with GPCP-SG calendar years 1986-2005.
    Control time labels are not historical forcing.
  authors:
  - beucher_romain
  maintainer:
  - beucher_romain
preprocessors:
  map:
    convert_units:
      units: mm day-1
    climate_statistics:
      period: full
    regrid:
      target_grid: 2x2
      scheme:
        reference: esmf_regrid.schemes:ESMFAreaWeighted
  zonal:
    convert_units:
      units: mm day-1
    climate_statistics:
      period: full
    regrid:
      target_grid: 2x2
      scheme:
        reference: esmf_regrid.schemes:ESMFAreaWeighted
    zonal_statistics:
      operator: mean
  annual:
    convert_units:
      units: mm day-1
    area_statistics:
      operator: mean
    climate_statistics:
      period: month
  default: {}
diagnostics:
  map:
    description: Monthly precipitation map
    variables:
      pr:
        mip: Amon
        preprocessor: map
        timerange: 1986/2005
    scripts:
      plot:
        script: monitor/multi_datasets.py
        plot_folder: '{plot_dir}'
        plot_filename: '{plot_type}_{real_name}_{alias}_{mip}'
        group_variables_by: variable_group
        plots:
          map: {}
  zonal:
    description: Monthly precipitation zonal
    variables:
      pr:
        mip: Amon
        preprocessor: zonal
        timerange: 1986/2005
    scripts:
      plot:
        script: monitor/multi_datasets.py
        plot_folder: '{plot_dir}'
        plot_filename: '{plot_type}_{real_name}_{alias}_{mip}'
        group_variables_by: variable_group
        plots:
          variable_vs_lat: {}
  annual:
    description: Monthly precipitation annual
    variables:
      pr:
        mip: Amon
        preprocessor: annual
        timerange: 1986/2005
    scripts:
      plot:
        script: monitor/multi_datasets.py
        plot_folder: '{plot_dir}'
        plot_filename: '{plot_type}_{real_name}_{alias}_{mip}'
        group_variables_by: variable_group
        plots:
          annual_cycle: {}
datasets:
- dataset: ACCESS-CM3
  exp: cm3-run-27-07-2026-PD-control
  ensemble: ''
  grid: um-native
  version: enso-native-20261130
  project: native_cm3
  alias: ACCESS-CM3-PD
- dataset: ACCESS-CM3
  exp: cm3-run-27-07-2026-PI-control
  ensemble: ''
  grid: um-native
  version: enso-native-20261130
  project: native_cm3
  alias: ACCESS-CM3-PI
- dataset: GPCP-SG
  project: OBS
  type: sat
  tier: 2
  version: '2.3'
  alias: GPCP-SG
  reference_for_monitor_diags: true
```

<!-- {% endraw %} -->
