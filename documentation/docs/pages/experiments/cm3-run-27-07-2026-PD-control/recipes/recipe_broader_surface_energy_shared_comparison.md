<!-- {% raw %} -->
# recipe_broader_surface_energy_shared_comparison

ESMValTool recipe that produced the figures for experiment **cm3-run-27-07-2026-PD-control**. [Back to the figures](../recipe_broader_surface_energy_shared_comparison.md).

These figures were made by running ESMValTool outside mkfigs; mkfigs only collected and published them.

| | |
|---|---|
| Recipe | `cm3/broader/recipe_broader_surface_energy_shared_comparison.yml` |
| Run | ESMValTool Studio block *CM3 · PD control* (PD control · December campaign) |
| Run started | 2026-12-04 09:24 UTC |
| ESMValTool exit status | 0 (passed) |
| Run directory (Gadi) | `/g/data/zv30/esmvaltool-results/studio-6e1942970b0f12e6/items/16/output/recipe_20261204_092448` |
| Plots | 24 |
| ESMValCore | 2.15.0 |
| ESMValTool | 2.15.0 |
| access_moppy | 1.8.5 |

> Experiment: cm3-run-27-07-2026-PD-control. Existing December campaign outputs. Shared comparison jobs are labelled and linked into each participating experiment; their figures may include the other experiments. These links do not represent additional computation. Passed means ESMValTool exited with code 0; it does not establish scientific correctness. Supplementary corrected plots remain in the separate history entry.

**Provenance:** [recipe_broader_surface_energy_shared_comparison_provenance.zip](../../../../assets/experiments/cm3-run-27-07-2026-PD-control/recipe_broader_surface_energy_shared_comparison_provenance.zip) holds this run's filled recipe, ESMValTool's per-plot provenance (`*_provenance.xml`) and citations (`*_citation.bibtex`), its main log and the diagnostic source code.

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
  title: ACCESS-CM3 PD/PI surface radiative and turbulent fluxes
  description: Adapted ESMValTool monitor and model-evaluation diagnostics. PD/PI
    control model years retain their experiment identities; these are not transient
    historical simulations. Native near-surface air temperature is sampled at 1.5
    m.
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
    description: ACCESS-CM3 PD/PI surface radiative and turbulent fluxes map
    variables:
      rsds:
        mip: Amon
        preprocessor: map
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        timerange: 1986/2005
      rsus:
        mip: Amon
        preprocessor: map
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        timerange: 1986/2005
      rlds:
        mip: Amon
        preprocessor: map
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        timerange: 1986/2005
      rlus:
        mip: Amon
        preprocessor: map
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        timerange: 1986/2005
      rsns:
        mip: Amon
        preprocessor: map
        derive: true
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        timerange: 1986/2005
      rlns:
        mip: Amon
        preprocessor: map
        derive: true
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        timerange: 1986/2005
      hfls:
        mip: Amon
        preprocessor: map
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        timerange: 1986/2005
      hfss:
        mip: Amon
        preprocessor: map
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        timerange: 1986/2005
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
    description: ACCESS-CM3 PD/PI surface radiative and turbulent fluxes zonal
    variables:
      rsds:
        mip: Amon
        preprocessor: zonal
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        timerange: 1986/2005
      rsus:
        mip: Amon
        preprocessor: zonal
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        timerange: 1986/2005
      rlds:
        mip: Amon
        preprocessor: zonal
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        timerange: 1986/2005
      rlus:
        mip: Amon
        preprocessor: zonal
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        timerange: 1986/2005
      rsns:
        mip: Amon
        preprocessor: zonal
        derive: true
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        timerange: 1986/2005
      rlns:
        mip: Amon
        preprocessor: zonal
        derive: true
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        timerange: 1986/2005
      hfls:
        mip: Amon
        preprocessor: zonal
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        timerange: 1986/2005
      hfss:
        mip: Amon
        preprocessor: zonal
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        timerange: 1986/2005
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
    description: ACCESS-CM3 PD/PI surface radiative and turbulent fluxes annual
    variables:
      rsds:
        mip: Amon
        preprocessor: annual
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        timerange: 1986/2005
      rsus:
        mip: Amon
        preprocessor: annual
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        timerange: 1986/2005
      rlds:
        mip: Amon
        preprocessor: annual
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        timerange: 1986/2005
      rlus:
        mip: Amon
        preprocessor: annual
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        timerange: 1986/2005
      rsns:
        mip: Amon
        preprocessor: annual
        derive: true
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        timerange: 1986/2005
      rlns:
        mip: Amon
        preprocessor: annual
        derive: true
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        timerange: 1986/2005
      hfls:
        mip: Amon
        preprocessor: annual
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        timerange: 1986/2005
      hfss:
        mip: Amon
        preprocessor: annual
        ensemble: ''
        grid: um-native
        version: campaign-extended-v2
        project: native_cm3
        timerange: 1986/2005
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
  alias: ACCESS-CM3-PD
- dataset: ACCESS-CM3
  exp: cm3-run-27-07-2026-PI-control
  alias: ACCESS-CM3-PI
  reference_for_monitor_diags: true
```

<!-- {% endraw %} -->
