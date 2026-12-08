<!-- {% raw %} -->
# recipe_PI_feedback

ESMValTool recipe that produced the figures for experiment **cm3-run-27-07-2026-PI-control**. [Back to the figures](../recipe_PI_feedback.md).

These figures were made by running ESMValTool outside mkfigs; mkfigs only collected and published them.

| | |
|---|---|
| Recipe | `cm3/PI/recipe_PI_feedback.yml` |
| Run | ESMValTool Studio block *CM3 · PI control* (PI control · December campaign) |
| Run started | 2026-12-04 08:24 UTC |
| ESMValTool exit status | 0 (passed) |
| Run directory (Gadi) | `/g/data/zv30/esmvaltool-results/studio-92f75cd8c9d1bb6e/items/5/output/recipe_20261204_082424` |
| Plots | 12 |
| ESMValCore | 2.15.0 |
| ESMValTool | 2.15.0 |
| access_moppy | 1.8.5 |

> Experiment: cm3-run-27-07-2026-PI-control. Existing December campaign outputs. Shared comparison jobs are labelled and linked into each participating experiment; their figures may include the other experiments. These links do not represent additional computation. Passed means ESMValTool exited with code 0; it does not establish scientific correctness. Supplementary corrected plots remain in the separate history entry.

**Provenance:** [recipe_PI_feedback_provenance.zip](../../../../assets/experiments/cm3-run-27-07-2026-PI-control/recipe_PI_feedback_provenance.zip) holds this run's filled recipe, ESMValTool's per-plot provenance (`*_provenance.xml`) and citations (`*_citation.bibtex`), its main log and the diagnostic source code.

## Diagnostic scripts

| Diagnostic | Script | sha256 |
|---|---|---|
| `feedback_metrics/plot_script` | `custom/diagnostics/feedback/feedback_metrics.py` | `ba6e93a56054` |
| `feedback_metrics/plot_level4_script` | `custom/diagnostics/feedback/feedback_metrics_lvl4.py` | `a61131fb0956` |

## Recipe

ESMValTool's resolved copy of the recipe (`*_filled.yml`), i.e. what actually ran.

```yaml
documentation:
  description: "Native ACCESS-CM3 pre-industrial control cm3-run-27-07-2026-PI-control,\
    \ model years 1993-2005; reference calendar years 1993-2005. Model time labels\
    \ are not historical forcing. MOPPy CMORises supported native inputs on the fly.\
    \ Original ENSO diagnostic algorithms and reference products are retained; native_cm3\
    \ is selected as a model project. Reproducing ENSO feedback metrics by Yann Planton\
    \ CMEMS sea-level reference begins in 1993; this 13-year pre-industrial-control\
    \ sample uses model/reference years 1993\u20132005. Native zos profile repair\
    \ moves fixed linear spatial aggregation before temporal operations, preserving\
    \ each original temporal order and early-region extraction. Full-period native/CMEMS\
    \ commutation proof and raw zos parity saved separately; no missing data filled.\
    \ Equatorial SST now explicitly converts absolute temperature to degC before the\
    \ unchanged mask, regrid, regional extraction, detrend, meridional mean and monthly\
    \ anomaly sequence. This prevents an inherited default-order Kelvin offset in\
    \ stored anomalies."
  title: CM3 ENSO feedback | cm3-run-27-07-2026-PI-control | 1993-2005
  authors:
  - chun_felicity
  - planton_yann
  - beucher_romain
  - sullivan_arnold
  - gillet_zoe
  maintainer:
  - chun_felicity
preprocessors:
  base_east:
    custom_order: true
    convert_units:
      units: degC
    mask_landsea:
      mask_out: land
    extract_region:
      start_longitude: 210.0
      end_longitude: 270.0
      start_latitude: -5.0
      end_latitude: 5.0
    anomalies:
      period: monthly
    detrend:
      dimension: time
      method: linear
    regrid:
      target_grid: 1x1
      scheme: linear
    area_statistics:
      operator: mean
  west:
    custom_order: true
    convert_units:
      units: 1e-3 N/m2
    mask_landsea:
      mask_out: land
    extract_region:
      start_longitude: 160.0
      end_longitude: 210.0
      start_latitude: -5.0
      end_latitude: 5.0
    anomalies:
      period: monthly
    detrend:
      dimension: time
      method: linear
    regrid:
      target_grid: 1x1
      scheme: linear
    area_statistics:
      operator: mean
  taux_eqp:
    convert_units:
      units: 1e-3 N/m2
    mask_landsea:
      mask_out: land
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
    meridional_statistics:
      operator: mean
  ssh_eqp:
    custom_order: true
    mask_landsea:
      mask_out: land
    regrid:
      target_grid: 1x1
      scheme: linear
    extract_region:
      start_longitude: 150.0
      end_longitude: 270.0
      start_latitude: -5.0
      end_latitude: 5.0
    meridional_statistics:
      operator: mean
    detrend:
      dimension: time
      method: linear
    anomalies:
      period: monthly
    convert_units:
      units: cm
  ssh_east:
    custom_order: true
    convert_units:
      units: cm
    mask_landsea:
      mask_out: land
    extract_region:
      start_longitude: 210.0
      end_longitude: 270.0
      start_latitude: -5.0
      end_latitude: 5.0
    regrid:
      target_grid: 1x1
      scheme: linear
    area_statistics:
      operator: mean
    anomalies:
      period: monthly
    detrend:
      dimension: time
      method: linear
  ssh_eqp_area:
    custom_order: true
    mask_landsea:
      mask_out: land
    regrid:
      target_grid: 1x1
      scheme: linear
    extract_region:
      start_longitude: 150.0
      end_longitude: 270.0
      start_latitude: -5.0
      end_latitude: 5.0
    area_statistics:
      operator: mean
    detrend:
      dimension: time
      method: linear
    anomalies:
      period: monthly
    convert_units:
      units: cm
  sst_eqp_merid:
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
      end_longitude: 270.0
      start_latitude: -5.0
      end_latitude: 5.0
    detrend:
      dimension: time
      method: linear
    meridional_statistics:
      operator: mean
    anomalies:
      period: monthly
  hf_east:
    custom_order: true
    convert_units:
      units: W m-2
    mask_landsea:
      mask_out: land
    extract_region:
      start_longitude: 210.0
      end_longitude: 270.0
      start_latitude: -5.0
      end_latitude: 5.0
    anomalies:
      period: monthly
    detrend:
      dimension: time
      method: linear
    regrid:
      target_grid: 1x1
      scheme: linear
    area_statistics:
      operator: mean
  default: {}
diagnostics:
  feedback_metrics:
    description: run preprocessors on variables for ENSO metrics
    variables:
      sst_east:
        short_name: ts
        mip: Amon
        preprocessor: base_east
        timerange: 1993/2005
        additional_datasets:
        - dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PI-control
          ensemble: ''
          grid: um-native
          version: enso-native-20261130
          frequency: mon
          project: native_cm3
        - dataset: HadISST
          project: OBS
          type: reanaly
          tier: 2
          version: '1'
      sst_eqp:
        short_name: ts
        mip: Amon
        preprocessor: sst_eqp_merid
        timerange: 1993/2005
        additional_datasets:
        - dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PI-control
          ensemble: ''
          grid: um-native
          version: enso-native-20261130
          frequency: mon
          project: native_cm3
        - dataset: HadISST
          project: OBS
          type: reanaly
          tier: 2
          version: '1'
      taux_west:
        short_name: tauu
        mip: Amon
        preprocessor: west
        timerange: 1993/2005
        additional_datasets:
        - dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PI-control
          ensemble: ''
          grid: um-native
          version: enso-native-20261130
          frequency: mon
          project: native_cm3
        - dataset: NCEP-DOE-R2
          project: OBS6
          type: reanaly
          tier: 2
          version: '2'
      taux_eqp:
        short_name: tauu
        mip: Amon
        preprocessor: taux_eqp
        timerange: 1993/2005
        additional_datasets:
        - dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PI-control
          ensemble: ''
          grid: um-native
          version: enso-native-20261130
          frequency: mon
          project: native_cm3
        - dataset: NCEP-DOE-R2
          project: OBS6
          type: reanaly
          tier: 2
          version: '2'
      ssh_east:
        short_name: zos
        mip: Omon
        preprocessor: ssh_east
        timerange: 1993/2005
        additional_datasets:
        - dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PI-control
          ensemble: ''
          grid: mom6-t
          version: enso-daily-native-v1
          frequency: mon
          project: native_cm3
          supplementary_variables:
          - short_name: sftof
            mip: Ofx
            frequency: fx
          - short_name: areacello
            mip: Ofx
            frequency: fx
        - dataset: CMEMS
          project: OBS6
          type: sat
          tier: 2
          version: SEALEVEL-GLO-PHY-L4
      ssh_eqp:
        short_name: zos
        mip: Omon
        preprocessor: ssh_eqp
        timerange: 1993/2005
        additional_datasets:
        - dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PI-control
          ensemble: ''
          grid: mom6-t
          version: enso-daily-native-v1
          frequency: mon
          project: native_cm3
          supplementary_variables:
          - short_name: sftof
            mip: Ofx
            frequency: fx
        - dataset: CMEMS
          project: OBS6
          type: sat
          tier: 2
          version: SEALEVEL-GLO-PHY-L4
      ssh_eqp_area:
        short_name: zos
        mip: Omon
        preprocessor: ssh_eqp_area
        timerange: 1993/2005
        additional_datasets:
        - dataset: ACCESS-CM3
          exp: cm3-run-27-07-2026-PI-control
          ensemble: ''
          grid: mom6-t
          version: enso-daily-native-v1
          frequency: mon
          project: native_cm3
          supplementary_variables:
          - short_name: sftof
            mip: Ofx
            frequency: fx
          - short_name: areacello
            mip: Ofx
            frequency: fx
        - dataset: CMEMS
          project: OBS6
          type: sat
          tier: 2
          version: SEALEVEL-GLO-PHY-L4
    scripts:
      plot_script:
        script: /scratch/iq82/rb5533/cm3-evaluation-20261204/diagnostics/feedback/feedback_metrics.py
      plot_level4_script:
        script: /scratch/iq82/rb5533/cm3-evaluation-20261204/diagnostics/feedback/feedback_metrics_lvl4.py
datasets: []
```

<!-- {% endraw %} -->
