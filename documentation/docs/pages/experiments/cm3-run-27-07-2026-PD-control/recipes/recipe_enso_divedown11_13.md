<!-- {% raw %} -->
# recipe_enso_divedown11_13

ESMValTool recipe that produced the figures for experiment **cm3-run-27-07-2026-PD-control**. [Back to the figures](../recipe_enso_divedown11_13.md).

These figures were made by running ESMValTool outside mkfigs; mkfigs only collected and published them.

| | |
|---|---|
| Recipe | `enso/recipe_enso_divedown11_13.yml` |
| Run | ESMValTool Studio block *CM3 · PD control* (PD control · December campaign) |
| Run started | 2026-12-04 09:20 UTC |
| ESMValTool exit status | 0 (passed) |
| Run directory (Gadi) | `/g/data/zv30/esmvaltool-results/studio-6e1942970b0f12e6/items/3/output/recipe_20261204_092039` |
| Plots | 8 |
| ESMValCore | 2.15.0 |
| ESMValTool | 2.15.0 |
| access_moppy | 1.8.5 |

> Experiment: cm3-run-27-07-2026-PD-control. Existing December campaign outputs. Shared comparison jobs are labelled and linked into each participating experiment; their figures may include the other experiments. These links do not represent additional computation. Passed means ESMValTool exited with code 0; it does not establish scientific correctness. Supplementary corrected plots remain in the separate history entry.

**Provenance:** [recipe_enso_divedown11_13_provenance.zip](../../../../assets/experiments/cm3-run-27-07-2026-PD-control/recipe_enso_divedown11_13_provenance.zip) holds this run's filled recipe, ESMValTool's per-plot provenance (`*_provenance.xml`) and citations (`*_citation.bibtex`), its main log and the diagnostic source code.

## Diagnostic scripts

| Diagnostic | Script | sha256 |
|---|---|---|
| `diagnostic_metrics/seas_asym_amp_script` | `custom/diagnostics/enso_divedowns/ampseasskew_1113.py` | `5440a469ad85` |

## Recipe

ESMValTool's resolved copy of the recipe (`*_filled.yml`), i.e. what actually ran.

```yaml
documentation:
  description: Native ACCESS-CM3 present-day control cm3-run-27-07-2026-PD-control,
    model years 1986-2005; reference calendar years 1986-2005. Model time labels are
    not historical forcing. MOPPy CMORises supported native inputs on the fly. Original
    ENSO diagnostic algorithms and reference products are retained; native_cm3 is
    selected as a model project. Reproducing basic ENSO amplitude, seasonality, skewness
    dive down metrics Native SST is CMORised as daily Oday.tos by the frozen daily-native-v1
    adapter. Every SST profile explicitly begins monthly_statistics(mean, mdtol=0),
    preserving complete-month strict missing-data handling; already-monthly references
    retain their monthly values. The model uses its exact native wet mask when land
    masking is requested. Native SST remains daily through MOPPy CMORisation (Oday);
    the explicit first recipe step monthly_statistics(mean, mdtol=0) forms monthly
    means before the unchanged ENSO preprocessing.
  title: CM3 ENSO divedown11_13 | cm3-run-27-07-2026-PD-control | 1986-2005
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
    mask_landsea:
      mask_out: land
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
    mask_landsea:
      mask_out: land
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
    mask_landsea:
      mask_out: land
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
    mask_landsea:
      mask_out: land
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
    mask_landsea:
      mask_out: land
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
    mask_landsea:
      mask_out: land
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
          - short_name: sftof
            mip: Ofx
            frequency: fx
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
          supplementary_variables:
          - short_name: sftof
            mip: Ofx
            frequency: fx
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
          supplementary_variables:
          - short_name: sftof
            mip: Ofx
            frequency: fx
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
          supplementary_variables:
          - short_name: sftof
            mip: Ofx
            frequency: fx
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
          supplementary_variables:
          - short_name: sftof
            mip: Ofx
            frequency: fx
    scripts:
      seas_asym_amp_script:
        script: /scratch/iq82/rb5533/cm3-evaluation-20261204/diagnostics/enso_divedowns/ampseasskew_1113.py
datasets:
- mip: Omon
  dataset: TROPFLUX
  project: OBS6
  type: reanaly
  tier: 2
  version: v1
```

<!-- {% endraw %} -->
