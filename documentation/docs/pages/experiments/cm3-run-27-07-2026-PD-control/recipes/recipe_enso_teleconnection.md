<!-- {% raw %} -->
# recipe_enso_teleconnection

ESMValTool recipe that produced the figures for experiment **cm3-run-27-07-2026-PD-control**. [Back to the figures](../recipe_enso_teleconnection.md).

These figures were made by running ESMValTool outside mkfigs; mkfigs only collected and published them.

| | |
|---|---|
| Recipe | `enso/recipe_enso_teleconnection.yml` |
| Run | ESMValTool Studio block *CM3 · PD control* (PD control · December campaign) |
| Run started | 2026-12-04 10:33 UTC |
| ESMValTool exit status | 0 (passed) |
| Run directory (Gadi) | `/g/data/zv30/esmvaltool-results/studio-6e1942970b0f12e6/items/9/output/recipe_20261204_103350` |
| Plots | 8 |
| ESMValCore | 2.15.0 |
| ESMValTool | 2.15.0 |
| access_moppy | 1.8.5 |

> Experiment: cm3-run-27-07-2026-PD-control. Existing December campaign outputs. Shared comparison jobs are labelled and linked into each participating experiment; their figures may include the other experiments. These links do not represent additional computation. Passed means ESMValTool exited with code 0; it does not establish scientific correctness. Supplementary corrected plots remain in the separate history entry.

**Provenance:** [recipe_enso_teleconnection_provenance.zip](../../../../assets/experiments/cm3-run-27-07-2026-PD-control/recipe_enso_teleconnection_provenance.zip) holds this run's filled recipe, ESMValTool's per-plot provenance (`*_provenance.xml`) and citations (`*_citation.bibtex`), its main log and the diagnostic source code.

## Diagnostic scripts

| Diagnostic | Script | sha256 |
|---|---|---|
| `diagnostic_metrics/plot_script` | `custom/diagnostics/teleconnections_metrics.py` | `b29464b04ffd` |

## Recipe

ESMValTool's resolved copy of the recipe (`*_filled.yml`), i.e. what actually ran.

```yaml
documentation:
  description: Native ACCESS-CM3 present-day control cm3-run-27-07-2026-PD-control,
    model years 1986-2005; reference calendar years 1986-2005. Model time labels are
    not historical forcing. MOPPy CMORises supported native inputs on the fly. Original
    ENSO diagnostic algorithms and reference products are retained; native_cm3 is
    selected as a model project. ENSO CLIVAR metrics - ENSO teleconnections
  title: CM3 ENSO teleconnection | cm3-run-27-07-2026-PD-control | 1986-2005
  authors:
  - chun_felicity
  - planton_yann
  - beucher_romain
  - sullivan_arnold
  - chung_christine
  maintainer:
  - chun_felicity
preprocessors:
  base_enso:
    custom_order: true
    convert_units:
      units: degC
    anomalies:
      period: monthly
    detrend:
      dimension: time
      method: linear
    regrid:
      target_grid: 1x1
      scheme: linear
    extract_region:
      start_longitude: 190.0
      end_longitude: 240.0
      start_latitude: -5.0
      end_latitude: 5.0
  enso_sst:
    custom_order: true
    convert_units:
      units: degC
    anomalies:
      period: monthly
    detrend:
      dimension: time
      method: linear
    regrid:
      target_grid: 1x1
      scheme: linear
    extract_region:
      start_longitude: 190.0
      end_longitude: 240.0
      start_latitude: -5.0
      end_latitude: 5.0
    mask_landsea:
      mask_out: land
    area_statistics:
      operator: mean
  global_pr:
    custom_order: true
    convert_units:
      units: mm/day
    anomalies:
      period: monthly
    detrend:
      dimension: time
      method: linear
    regrid:
      target_grid: 1x1
      scheme: linear
    extract_region:
      start_longitude: 0.0
      end_longitude: 360.0
      start_latitude: -60.0
      end_latitude: 60.0
  global_sst:
    custom_order: true
    convert_units:
      units: degC
    anomalies:
      period: monthly
    detrend:
      dimension: time
      method: linear
    regrid:
      target_grid: 1x1
      scheme: linear
    extract_region:
      start_longitude: 0.0
      end_longitude: 360.0
      start_latitude: -60.0
      end_latitude: 60.0
  mask_sea:
    extract_time:
      start_year: 1986
      start_month: 1
      start_day: 1
      end_year: 1986
      end_month: 1
      end_day: 31
    regrid:
      target_grid: 1x1
      scheme: linear
    extract_region:
      start_longitude: 0.0
      end_longitude: 360.0
      start_latitude: -60.0
      end_latitude: 60.0
    mask_landsea:
      mask_out: sea
  nino34_sstadec:
    custom_order: true
    convert_units:
      units: degC
    anomalies:
      period: monthly
    detrend:
      dimension: time
      method: linear
    regrid:
      target_grid: 1x1
      scheme: linear
    extract_region:
      start_longitude: 150.0
      end_longitude: 270.0
      start_latitude: -5.0
      end_latitude: 5.0
    rolling_window_statistics:
      coordinate: time
      operator: mean
      window_length: 5
    area_statistics:
      operator: mean
    extract_month:
      month: 12
  default: {}
diagnostics:
  diagnostic_metrics:
    description: run preprocessors on variables for ENSO metrics
    variables:
      tos_enso:
        short_name: ts
        mip: Amon
        preprocessor: enso_sst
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
          supplementary_variables:
          - short_name: sftlf
            mip: fx
      tos_global:
        short_name: ts
        mip: Amon
        preprocessor: global_sst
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
      pr_global:
        short_name: pr
        mip: Amon
        preprocessor: global_pr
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
      ts_enso_events:
        short_name: ts
        mip: Amon
        preprocessor: nino34_sstadec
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
      enso_mask:
        short_name: ts
        mip: Amon
        preprocessor: mask_sea
        exp: cm3-run-27-07-2026-PD-control
        ensemble: ''
        grid: um-native
        version: enso-native-20261130
        frequency: mon
        project: native_cm3
        timerange: 1986/2005
        additional_datasets:
        - dataset: ACCESS-CM3
    scripts:
      plot_script:
        script: /scratch/iq82/rb5533/cm3-evaluation-20261204/diagnostics/teleconnections_metrics.py
datasets: []
```

<!-- {% endraw %} -->
