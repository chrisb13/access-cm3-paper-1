<!-- {% raw %} -->
# recipe_enso_divedown910_1415

ESMValTool recipe that produced the figures for experiment **cm3-run-27-07-2026-PD-control**. [Back to the figures](../recipe_enso_divedown910_1415.md).

These figures were made by running ESMValTool outside mkfigs; mkfigs only collected and published them.

| | |
|---|---|
| Recipe | `enso/recipe_enso_divedown910_1415.yml` |
| Run | ESMValTool Studio block *CM3 · PD control* (PD control · December campaign) |
| Run started | 2026-12-04 10:15 UTC |
| ESMValTool exit status | 0 (passed) |
| Run directory (Gadi) | `/g/data/zv30/esmvaltool-results/studio-6e1942970b0f12e6/items/4/output/recipe_20261204_101519` |
| Plots | 8 |
| ESMValCore | 2.15.0 |
| ESMValTool | 2.15.0 |
| access_moppy | 1.8.5 |

> Experiment: cm3-run-27-07-2026-PD-control. Existing December campaign outputs. Shared comparison jobs are labelled and linked into each participating experiment; their figures may include the other experiments. These links do not represent additional computation. Passed means ESMValTool exited with code 0; it does not establish scientific correctness. Supplementary corrected plots remain in the separate history entry.

**Provenance:** [recipe_enso_divedown910_1415_provenance.zip](../../../../assets/experiments/cm3-run-27-07-2026-PD-control/recipe_enso_divedown910_1415_provenance.zip) holds this run's filled recipe, ESMValTool's per-plot provenance (`*_provenance.xml`) and citations (`*_citation.bibtex`), its main log and the diagnostic source code.

## Diagnostic scripts

| Diagnostic | Script | sha256 |
|---|---|---|
| `diagnostic_metrics/pattern_script` | `custom/diagnostics/enso_divedowns/pattern_9.py` | `a585ac2e549e` |
| `diagnostic_metrics/lifecycle_script` | `custom/diagnostics/enso_divedowns/lifecycle_10.py` | `a11975d26d0b` |
| `diagnostic_metrics/durationdiversity_script` | `custom/diagnostics/enso_divedowns/durdiver_1415.py` | `f051a457c631` |

## Recipe

ESMValTool's resolved copy of the recipe (`*_filled.yml`), i.e. what actually ran.

```yaml
documentation:
  description: Native ACCESS-CM3 present-day control cm3-run-27-07-2026-PD-control,
    model years 1986-2005; reference calendar years 1986-2005. Model time labels are
    not historical forcing. MOPPy CMORises supported native inputs on the fly. Original
    ENSO diagnostic algorithms and reference products are retained; native_cm3 is
    selected as a model project. Reproducing basic ENSO pattern, lifecycle, duration,
    diversity dive down figures
  title: CM3 ENSO divedown910_1415 | cm3-run-27-07-2026-PD-control | 1986-2005
  authors:
  - chun_felicity
  - planton_yann
  - beucher_romain
  - sullivan_arnold
  - chung_christine
  maintainer:
  - chun_felicity
preprocessors:
  ssta_enso:
    custom_order: true
    convert_units:
      units: degC
    regrid:
      target_grid: 1x1
      scheme: linear
    extract_region:
      start_longitude: 190.0
      end_longitude: 240.0
      start_latitude: -5.0
      end_latitude: 5.0
    rolling_window_statistics:
      coordinate: time
      operator: mean
      window_length: 5
    anomalies:
      period: monthly
  ssta_ninoarea:
    custom_order: true
    convert_units:
      units: degC
    regrid:
      target_grid: 1x1
      scheme: linear
    extract_region:
      start_longitude: 190.0
      end_longitude: 240.0
      start_latitude: -5.0
      end_latitude: 5.0
    rolling_window_statistics:
      coordinate: time
      operator: mean
      window_length: 5
    anomalies:
      period: monthly
    area_statistics:
      operator: mean
  ssta_dec_area:
    custom_order: true
    convert_units:
      units: degC
    regrid:
      target_grid: 1x1
      scheme: linear
    extract_region:
      start_longitude: 190.0
      end_longitude: 240.0
      start_latitude: -5.0
      end_latitude: 5.0
    rolling_window_statistics:
      coordinate: time
      operator: mean
      window_length: 5
    anomalies:
      period: monthly
    area_statistics:
      operator: mean
    extract_month:
      month: 12
  ssta_meridional:
    custom_order: true
    convert_units:
      units: degC
    regrid:
      target_grid: 1x1
      scheme: linear
    extract_region:
      start_longitude: 150.0
      end_longitude: 280.0
      start_latitude: -5.0
      end_latitude: 5.0
    rolling_window_statistics:
      coordinate: time
      operator: mean
      window_length: 5
    anomalies:
      period: monthly
    meridional_statistics:
      operator: mean
  ssta_pattern2:
    custom_order: true
    convert_units:
      units: degC
    regrid:
      target_grid: 1x1
      scheme: linear
    extract_region:
      start_longitude: 150.0
      end_longitude: 280.0
      start_latitude: -5.0
      end_latitude: 5.0
    rolling_window_statistics:
      coordinate: time
      operator: mean
      window_length: 5
    anomalies:
      period: monthly
    extract_month:
      month: 12
    meridional_statistics:
      operator: mean
  ssta_pattern_map:
    custom_order: true
    convert_units:
      units: degC
    regrid:
      target_grid: 1x1
      scheme: linear
    extract_region:
      start_longitude: 150.0
      end_longitude: 270.0
      start_latitude: -15.0
      end_latitude: 15.0
    rolling_window_statistics:
      coordinate: time
      operator: mean
      window_length: 5
    anomalies:
      period: monthly
    extract_month:
      month: 12
  enso_amplitude:
    custom_order: true
    convert_units:
      units: degC
    regrid:
      target_grid: 1x1
      scheme: linear
    extract_region:
      start_longitude: 190.0
      end_longitude: 240.0
      start_latitude: -5.0
      end_latitude: 5.0
    rolling_window_statistics:
      coordinate: time
      operator: mean
      window_length: 5
    anomalies:
      period: monthly
    area_statistics:
      operator: mean
    climate_statistics:
      operator: std_dev
      period: full
  enso_seas_asym:
    custom_order: true
    extract_region:
      start_longitude: 190.0
      end_longitude: 240.0
      start_latitude: -5.0
      end_latitude: 5.0
    convert_units:
      units: degC
    anomalies:
      period: monthly
    area_statistics:
      operator: mean
  default: {}
diagnostics:
  diagnostic_metrics:
    description: run preprocessors on variables for ENSO metrics
    variables:
      tos_patdiv1:
        short_name: tos
        mip: Omon
        preprocessor: ssta_dec_area
        timerange: 1986/2005
        additional_datasets:
        - dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PD-control
          ensemble: ''
          grid: mom6-t
          version: enso-native-20261130
          frequency: mon
          project: native_cm3
          supplementary_variables:
          - short_name: areacello
            mip: Ofx
            version: enso-daily-native-v1
            frequency: fx
      tos_lifdur1:
        short_name: tos
        mip: Omon
        preprocessor: ssta_ninoarea
        timerange: 1986/2005
        additional_datasets:
        - dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PD-control
          ensemble: ''
          grid: mom6-t
          version: enso-native-20261130
          frequency: mon
          project: native_cm3
          supplementary_variables:
          - short_name: areacello
            mip: Ofx
            version: enso-daily-native-v1
            frequency: fx
      tos_lifdurdiv2:
        short_name: tos
        mip: Omon
        preprocessor: ssta_meridional
        timerange: 1986/2005
        additional_datasets:
        - dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PD-control
          ensemble: ''
          grid: mom6-t
          version: enso-native-20261130
          frequency: mon
          project: native_cm3
      tos_pat2:
        short_name: tos
        mip: Omon
        preprocessor: ssta_pattern2
        timerange: 1986/2005
        additional_datasets:
        - dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PD-control
          ensemble: ''
          grid: mom6-t
          version: enso-native-20261130
          frequency: mon
          project: native_cm3
      tos_pat_map:
        short_name: tos
        mip: Omon
        preprocessor: ssta_pattern_map
        timerange: 1986/2005
        additional_datasets:
        - dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PD-control
          ensemble: ''
          grid: mom6-t
          version: enso-native-20261130
          frequency: mon
          project: native_cm3
    scripts:
      pattern_script:
        script: /scratch/iq82/rb5533/cm3-evaluation-20261204/diagnostics/enso_divedowns/pattern_9.py
      lifecycle_script:
        script: /scratch/iq82/rb5533/cm3-evaluation-20261204/diagnostics/enso_divedowns/lifecycle_10.py
      durationdiversity_script:
        script: /scratch/iq82/rb5533/cm3-evaluation-20261204/diagnostics/enso_divedowns/durdiver_1415.py
datasets:
- dataset: TROPFLUX
  project: OBS6
  type: reanaly
  tier: 2
  version: v1
```

<!-- {% endraw %} -->
