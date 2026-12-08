<!-- {% raw %} -->
# recipe_enso_climatology_level2_3

ESMValTool recipe that produced the figures for experiment **cm3-run-27-07-2026-PD-control**. [Back to the figures](../recipe_enso_climatology_level2_3.md).

These figures were made by running ESMValTool outside mkfigs; mkfigs only collected and published them.

| | |
|---|---|
| Recipe | `enso/recipe_enso_climatology_level2_3.yml` |
| Run | ESMValTool Studio block *CM3 · PD control* (PD control · December campaign) |
| Run started | 2026-12-04 08:36 UTC |
| ESMValTool exit status | 0 (passed) |
| Run directory (Gadi) | `/g/data/zv30/esmvaltool-results/studio-6e1942970b0f12e6/items/2/output/recipe_20261204_083636` |
| Plots | 10 |
| ESMValCore | 2.15.0 |
| ESMValTool | 2.15.0 |
| access_moppy | 1.8.5 |

> Experiment: cm3-run-27-07-2026-PD-control. Existing December campaign outputs. Shared comparison jobs are labelled and linked into each participating experiment; their figures may include the other experiments. These links do not represent additional computation. Passed means ESMValTool exited with code 0; it does not establish scientific correctness. Supplementary corrected plots remain in the separate history entry.

**Provenance:** [recipe_enso_climatology_level2_3_provenance.zip](../../../../assets/experiments/cm3-run-27-07-2026-PD-control/recipe_enso_climatology_level2_3_provenance.zip) holds this run's filled recipe, ESMValTool's per-plot provenance (`*_provenance.xml`) and citations (`*_citation.bibtex`), its main log and the diagnostic source code.

## Diagnostic scripts

| Diagnostic | Script | sha256 |
|---|---|---|
| `diagnostic_metrics/plot_script` | `custom/diagnostics/climatology_diagnosticlevel2.py` | `3ccdf2e9a67b` |
| `diagnostic_metrics/plotlevel3_script` | `custom/diagnostics/climatology_diagnosticlevel3.py` | `c8b988c08f50` |

## Recipe

ESMValTool's resolved copy of the recipe (`*_filled.yml`), i.e. what actually ran.

```yaml
documentation:
  description: Native ACCESS-CM3 present-day control cm3-run-27-07-2026-PD-control,
    model years 1986-2005; reference calendar years 1986-2005. Model time labels are
    not historical forcing. MOPPy CMORises supported native inputs on the fly. Original
    ENSO diagnostic algorithms and reference products are retained; native_cm3 is
    selected as a model project. ENSO CLIVAR metrics - background climatology diagnostic
    level 2 and 3
  title: CM3 ENSO climatology_level2_3 | cm3-run-27-07-2026-PD-control | 1986-2005
  authors:
  - chun_felicity
  - planton_yann
  - beucher_romain
  maintainer:
  - chun_felicity
preprocessors:
  map_bias_level2:
    custom_order: true
    climate_statistics:
      operator: mean
      period: full
    regrid:
      target_grid: 1x1
      scheme: linear
    extract_region:
      start_longitude: 150.0
      end_longitude: 270.0
      start_latitude: -15.0
      end_latitude: 15.0
  map_sea_cyclel2:
    custom_order: true
    climate_statistics:
      operator: mean
      period: monthly
    regrid:
      target_grid: 1x1
      scheme: linear
    extract_region:
      start_longitude: 150.0
      end_longitude: 270.0
      start_latitude: -15.0
      end_latitude: 15.0
  default: {}
diagnostics:
  diagnostic_metrics:
    description: run preprocessors on variables for background climatology diagnostic
      level 2
    variables:
      pr_bias:
        short_name: pr
        preprocessor: map_bias_level2
        mip: Amon
        timerange: 1986/2005
        additional_datasets:
        - dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PD-control
          ensemble: ''
          grid: um-native
          version: enso-native-20261130
          frequency: mon
          project: native_cm3
        - dataset: GPCP-SG
          project: OBS
          type: sat
          tier: 2
          version: '2.3'
      pr_seacycle:
        short_name: pr
        preprocessor: map_sea_cyclel2
        mip: Amon
        timerange: 1986/2005
        additional_datasets:
        - dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PD-control
          ensemble: ''
          grid: um-native
          version: enso-native-20261130
          frequency: mon
          project: native_cm3
        - dataset: GPCP-SG
          project: OBS
          type: sat
          tier: 2
          version: '2.3'
      sst_bias:
        short_name: tos
        preprocessor: map_bias_level2
        mip: Omon
        timerange: 1986/2005
        additional_datasets:
        - dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PD-control
          ensemble: ''
          grid: mom6-t
          version: enso-native-20261130
          frequency: mon
          project: native_cm3
        - dataset: HadISST
          project: OBS
          type: reanaly
          tier: 2
          version: '1'
      sst_seacycle:
        short_name: tos
        preprocessor: map_sea_cyclel2
        mip: Omon
        timerange: 1986/2005
        additional_datasets:
        - dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PD-control
          ensemble: ''
          grid: mom6-t
          version: enso-native-20261130
          frequency: mon
          project: native_cm3
        - dataset: HadISST
          project: OBS
          type: reanaly
          tier: 2
          version: '1'
      tauu_bias:
        short_name: tauu
        preprocessor: map_bias_level2
        mip: Amon
        timerange: 1986/2005
        additional_datasets:
        - dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PD-control
          ensemble: ''
          grid: um-native
          version: enso-native-20261130
          frequency: mon
          project: native_cm3
        - dataset: ERA-Interim
          project: OBS6
          type: reanaly
          tier: 3
          version: '1'
      tauu_seacycle:
        short_name: tauu
        preprocessor: map_sea_cyclel2
        mip: Amon
        timerange: 1986/2005
        additional_datasets:
        - dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PD-control
          ensemble: ''
          grid: um-native
          version: enso-native-20261130
          frequency: mon
          project: native_cm3
        - dataset: ERA-Interim
          project: OBS6
          type: reanaly
          tier: 3
          version: '1'
    scripts:
      plot_script:
        script: /scratch/iq82/rb5533/cm3-evaluation-20261204/diagnostics/climatology_diagnosticlevel2.py
      plotlevel3_script:
        script: /scratch/iq82/rb5533/cm3-evaluation-20261204/diagnostics/climatology_diagnosticlevel3.py
datasets: []
```

<!-- {% endraw %} -->
