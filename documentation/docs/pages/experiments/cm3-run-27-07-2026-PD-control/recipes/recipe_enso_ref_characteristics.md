<!-- {% raw %} -->
# recipe_enso_ref_characteristics

ESMValTool recipe that produced the figures for experiment **cm3-run-27-07-2026-PD-control**. [Back to the figures](../recipe_enso_ref_characteristics.md).

These figures were made by running ESMValTool outside mkfigs; mkfigs only collected and published them.

| | |
|---|---|
| Recipe | `enso/recipe_enso_ref_characteristics.yml` |
| Run | ESMValTool Studio block *CM3 · PD control* (PD control · December campaign) |
| Run started | 2026-12-04 10:46 UTC |
| ESMValTool exit status | 0 (passed) |
| Run directory (Gadi) | `/g/data/zv30/esmvaltool-results/studio-6e1942970b0f12e6/items/8/output/recipe_20261204_104643` |
| Plots | 23 |
| ESMValCore | 2.15.0 |
| ESMValTool | 2.15.0 |
| access_moppy | 1.8.5 |

> Experiment: cm3-run-27-07-2026-PD-control. Existing December campaign outputs. Shared comparison jobs are labelled and linked into each participating experiment; their figures may include the other experiments. These links do not represent additional computation. Passed means ESMValTool exited with code 0; it does not establish scientific correctness. Supplementary corrected plots remain in the separate history entry.

**Provenance:** [recipe_enso_ref_characteristics_provenance.zip](../../../../assets/experiments/cm3-run-27-07-2026-PD-control/recipe_enso_ref_characteristics_provenance.zip) holds this run's filled recipe, ESMValTool's per-plot provenance (`*_provenance.xml`) and citations (`*_citation.bibtex`), its main log and the diagnostic source code.

## Diagnostic scripts

| Diagnostic | Script | sha256 |
|---|---|---|
| `diagnostic_metrics/metrics_script` | `custom/diagnostics/enso_diag1metrics.py` | `7bfd689b427b` |
| `diagnostic_metrics/pattern_script` | `custom/diagnostics/enso_divedowns/pattern_9.py` | `a585ac2e549e` |
| `diagnostic_metrics/lifecycle_script` | `custom/diagnostics/enso_divedowns/lifecycle_10.py` | `a11975d26d0b` |
| `diagnostic_metrics/durationdiversity_script` | `custom/diagnostics/enso_divedowns/durdiver_1415.py` | `f051a457c631` |
| `diagnostic_seas_skew_amp/seas_asym_amp_script` | `custom/diagnostics/enso_divedowns/ampseasskew_1113.py` | `5440a469ad85` |

## Recipe

ESMValTool's resolved copy of the recipe (`*_filled.yml`), i.e. what actually ran.

```yaml
documentation:
  description: ENSO CLIVAR metrics by Yann Planton - basic ENSO characteristics for
    use in REF Native ACCESS-CM3 present-day control cm3-run-27-07-2026-PD-control,
    model years 1986-2005 versus reference calendar years 1986-2005; not historical
    forcing. This REF configuration preserves its distinct observed products and preprocessing,
    using MOPPy native inputs. Native SST is CMORised as daily Oday.tos by the frozen
    daily-native-v1 adapter. Every SST profile explicitly begins monthly_statistics(mean,
    mdtol=0), preserving complete-month strict missing-data handling; already-monthly
    references retain their monthly values. The model uses its exact native wet mask
    when land masking is requested.
  title: CM3 ENSO ref_characteristics | cm3-run-27-07-2026-PD-control | 1986-2005
  authors:
  - chun_felicity
  - beucher_romain
  - sullivan_arnold
  - planton_yann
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
    monthly_statistics:
      operator: mean
      mdtol: 0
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
    monthly_statistics:
      operator: mean
      mdtol: 0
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
    monthly_statistics:
      operator: mean
      mdtol: 0
    convert_units:
      units: degC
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
    anomalies:
      period: monthly
    meridional_statistics:
      operator: mean
  ssta_pattern2:
    custom_order: true
    monthly_statistics:
      operator: mean
      mdtol: 0
    convert_units:
      units: degC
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
    anomalies:
      period: monthly
    extract_month:
      month: 12
    meridional_statistics:
      operator: mean
  enso_amplitude:
    custom_order: true
    monthly_statistics:
      operator: mean
      mdtol: 0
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
    monthly_statistics:
      operator: mean
      mdtol: 0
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
  ssta_pattern_map:
    custom_order: true
    monthly_statistics:
      operator: mean
      mdtol: 0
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
  ssta_seasamp:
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
    anomalies:
      period: monthly
  enso_amp3:
    custom_order: true
    monthly_statistics:
      operator: mean
      mdtol: 0
    convert_units:
      units: degC
    regrid:
      target_grid: 1x1
      scheme: linear
    extract_region:
      start_longitude: 120.0
      end_longitude: 280.0
      start_latitude: -15.0
      end_latitude: 15.0
    anomalies:
      period: monthly
    climate_statistics:
      operator: std_dev
      period: full
  enso_seas_2:
    custom_order: true
    monthly_statistics:
      operator: mean
      mdtol: 0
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
    anomalies:
      period: monthly
    area_statistics:
      operator: mean
    climate_statistics:
      operator: std_dev
      period: monthly
  enso_seas_3:
    custom_order: true
    monthly_statistics:
      operator: mean
      mdtol: 0
    convert_units:
      units: degC
    regrid:
      target_grid: 1x1
      scheme: linear
    extract_region:
      start_longitude: 130.0
      end_longitude: 280.0
      start_latitude: -5.0
      end_latitude: 5.0
    anomalies:
      period: monthly
    meridional_statistics:
      operator: mean
    climate_statistics:
      operator: std_dev
      period: monthly
  enso_seas_4:
    custom_order: true
    monthly_statistics:
      operator: mean
      mdtol: 0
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
    anomalies:
      period: monthly
    meridional_statistics:
      operator: mean
  enso_asymmetry:
    custom_order: true
    monthly_statistics:
      operator: mean
      mdtol: 0
    convert_units:
      units: degC
    regrid:
      target_grid: 1x1
      scheme: linear
    extract_region:
      start_longitude: 120.0
      end_longitude: 290.0
      start_latitude: -15.0
      end_latitude: 15.0
    anomalies:
      period: monthly
  default: {}
diagnostics:
  diagnostic_metrics:
    description: run preprocessors on variables for ENSO metrics
    variables:
      tos_seas_asym:
        short_name: tos
        preprocessor: enso_seas_asym
        timerange: 1986/2005
        additional_datasets:
        - mip: Oday
          dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PD-control
          ensemble: ''
          grid: mom6-t
          version: enso-daily-native-v1
          frequency: day
          project: native_cm3
          supplementary_variables:
          - short_name: areacello
            mip: Ofx
            frequency: fx
      tos_amp:
        short_name: tos
        preprocessor: enso_amplitude
        timerange: 1986/2005
        additional_datasets:
        - mip: Oday
          dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PD-control
          ensemble: ''
          grid: mom6-t
          version: enso-daily-native-v1
          frequency: day
          project: native_cm3
          supplementary_variables:
          - short_name: areacello
            mip: Ofx
            frequency: fx
      tos_patdiv1:
        short_name: tos
        preprocessor: ssta_dec_area
        timerange: 1986/2005
        additional_datasets:
        - mip: Oday
          dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PD-control
          ensemble: ''
          grid: mom6-t
          version: enso-daily-native-v1
          frequency: day
          project: native_cm3
          supplementary_variables:
          - short_name: areacello
            mip: Ofx
            frequency: fx
      tos_lifdur1:
        short_name: tos
        preprocessor: ssta_ninoarea
        timerange: 1986/2005
        additional_datasets:
        - mip: Oday
          dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PD-control
          ensemble: ''
          grid: mom6-t
          version: enso-daily-native-v1
          frequency: day
          project: native_cm3
          supplementary_variables:
          - short_name: areacello
            mip: Ofx
            frequency: fx
      tos_lifdurdiv2:
        short_name: tos
        preprocessor: ssta_meridional
        timerange: 1986/2005
        additional_datasets:
        - mip: Oday
          dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PD-control
          ensemble: ''
          grid: mom6-t
          version: enso-daily-native-v1
          frequency: day
          project: native_cm3
      tos_pat2:
        short_name: tos
        preprocessor: ssta_pattern2
        timerange: 1986/2005
        additional_datasets:
        - mip: Oday
          dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PD-control
          ensemble: ''
          grid: mom6-t
          version: enso-daily-native-v1
          frequency: day
          project: native_cm3
      tos_pat_map:
        short_name: tos
        preprocessor: ssta_pattern_map
        timerange: 1986/2005
        additional_datasets:
        - mip: Oday
          dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PD-control
          ensemble: ''
          grid: mom6-t
          version: enso-daily-native-v1
          frequency: day
          project: native_cm3
    scripts:
      metrics_script:
        script: /scratch/iq82/rb5533/cm3-evaluation-20261204/diagnostics/enso_diag1metrics.py
      pattern_script:
        script: /scratch/iq82/rb5533/cm3-evaluation-20261204/diagnostics/enso_divedowns/pattern_9.py
      lifecycle_script:
        script: /scratch/iq82/rb5533/cm3-evaluation-20261204/diagnostics/enso_divedowns/lifecycle_10.py
      durationdiversity_script:
        script: /scratch/iq82/rb5533/cm3-evaluation-20261204/diagnostics/enso_divedowns/durdiver_1415.py
  diagnostic_seas_skew_amp:
    description: Assymetry, amplitude, seasonality divedowns
    variables:
      tos_seas_area:
        short_name: tos
        preprocessor: enso_seas_2
        timerange: 1986/2005
        additional_datasets:
        - mip: Oday
          dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PD-control
          ensemble: ''
          grid: mom6-t
          version: enso-daily-native-v1
          frequency: day
          project: native_cm3
          supplementary_variables:
          - short_name: areacello
            mip: Ofx
            frequency: fx
      tos_seas_meri:
        short_name: tos
        preprocessor: enso_seas_3
        timerange: 1986/2005
        additional_datasets:
        - mip: Oday
          dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PD-control
          ensemble: ''
          grid: mom6-t
          version: enso-daily-native-v1
          frequency: day
          project: native_cm3
      tos_seas_split:
        short_name: tos
        preprocessor: enso_seas_4
        timerange: 1986/2005
        additional_datasets:
        - mip: Oday
          dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PD-control
          ensemble: ''
          grid: mom6-t
          version: enso-daily-native-v1
          frequency: day
          project: native_cm3
      tos_amp:
        short_name: tos
        preprocessor: enso_amp3
        timerange: 1986/2005
        additional_datasets:
        - mip: Oday
          dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PD-control
          ensemble: ''
          grid: mom6-t
          version: enso-daily-native-v1
          frequency: day
          project: native_cm3
      tos_asym:
        short_name: tos
        preprocessor: enso_asymmetry
        timerange: 1986/2005
        additional_datasets:
        - mip: Oday
          dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PD-control
          ensemble: ''
          grid: mom6-t
          version: enso-daily-native-v1
          frequency: day
          project: native_cm3
    scripts:
      seas_asym_amp_script:
        script: /scratch/iq82/rb5533/cm3-evaluation-20261204/diagnostics/enso_divedowns/ampseasskew_1113.py
datasets:
- mip: Omon
  dataset: TROPFLUX
  version: v2
  project: OBS6
  type: reanaly
  tier: 2
```

<!-- {% endraw %} -->
