<!-- {% raw %} -->
# recipe_enso_feedbacknhf

ESMValTool recipe that produced the figures for experiment **cm3-run-27-07-2026-PD-control**. [Back to the figures](../recipe_enso_feedbacknhf.md).

These figures were made by running ESMValTool outside mkfigs; mkfigs only collected and published them.

| | |
|---|---|
| Recipe | `enso/recipe_enso_feedbacknhf.yml` |
| Run | ESMValTool Studio block *CM3 · PD control* (PD control · December campaign) |
| Run started | 2026-12-04 08:21 UTC |
| ESMValTool exit status | 0 (passed) |
| Run directory (Gadi) | `/g/data/zv30/esmvaltool-results/studio-6e1942970b0f12e6/items/6/output/recipe_20261204_082118` |
| Plots | 4 |
| ESMValCore | 2.15.0 |
| ESMValTool | 2.15.0 |
| access_moppy | 1.8.5 |

> Experiment: cm3-run-27-07-2026-PD-control. Existing December campaign outputs. Shared comparison jobs are labelled and linked into each participating experiment; their figures may include the other experiments. These links do not represent additional computation. Passed means ESMValTool exited with code 0; it does not establish scientific correctness. Supplementary corrected plots remain in the separate history entry.

**Provenance:** [recipe_enso_feedbacknhf_provenance.zip](../../../../assets/experiments/cm3-run-27-07-2026-PD-control/recipe_enso_feedbacknhf_provenance.zip) holds this run's filled recipe, ESMValTool's per-plot provenance (`*_provenance.xml`) and citations (`*_citation.bibtex`), its main log and the diagnostic source code.

## Diagnostic scripts

| Diagnostic | Script | sha256 |
|---|---|---|
| `nhf_metrics/plot_script` | `custom/diagnostics-feedbacknhf-total/feedback_nhf_metric.py` | `e9cef3103b1d` |
| `nhf_metrics_34/plot_34` | `custom/diagnostics-feedbacknhf-total/feedback_nhf_lvl3_4.py` | `5d3872ff0aa8` |

## Recipe

ESMValTool's resolved copy of the recipe (`*_filled.yml`), i.e. what actually ran.

```yaml
documentation:
  description: 'Native ACCESS-CM3 present-day control cm3-run-27-07-2026-PD-control,
    model years 1986-2005; reference calendar years 1986-2005. Model time labels are
    not historical forcing. MOPPy CMORises supported native inputs on the fly. Original
    ENSO diagnostic algorithms and reference products are retained; native_cm3 is
    selected as a model project. Reproducing ENSO feedback NHF metrics This compatible
    variant uses native Omon.hfds total downward ocean heat flux, matching the TROPFLUX
    hfds variable and direction. Copied diagnostics preserve downward hfds; their
    original regression and nonlinear metric calculations are unchanged. For NHF,
    fixed-domain spatial aggregation precedes temporal operations to avoid the installed
    detrend routine inspecting masked land NaNs. Original temporal order is retained
    separately: hf_east anomalies then detrend; nhf_eqp detrend then anomalies. Bounds
    and operations are unchanged; full-period native and reference commutation proof
    is required before submission.'
  title: CM3 ENSO total downward heat-flux feedback | cm3-run-27-07-2026-PD-control
    | 1986-2005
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
    anomalies:
      period: monthly
    detrend:
      dimension: time
      method: linear
    regrid:
      target_grid: 1x1
      scheme: linear
    extract_region:
      start_longitude: 210.0
      end_longitude: 270.0
      start_latitude: -5.0
      end_latitude: 5.0
    area_statistics:
      operator: mean
  nhf_eqp:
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
      units: W m-2
  sst_eqp_area:
    custom_order: true
    convert_units:
      units: degC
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
    area_statistics:
      operator: mean
  hf_east:
    custom_order: true
    convert_units:
      units: W m-2
    mask_landsea:
      mask_out: land
    regrid:
      target_grid: 1x1
      scheme: linear
    extract_region:
      start_longitude: 210.0
      end_longitude: 270.0
      start_latitude: -5.0
      end_latitude: 5.0
    area_statistics:
      operator: mean
    anomalies:
      period: monthly
    detrend:
      dimension: time
      method: linear
  default: {}
diagnostics:
  nhf_metrics:
    description: run for SST NHF metrics level 1 and 2
    variables:
      sst_east:
        short_name: ts
        mip: Amon
        preprocessor: base_east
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
      nhf_east_mod:
        short_name: hfds
        mip: Omon
        preprocessor: hf_east
        exp: cm3-run-27-07-2026-PD-control
        ensemble: ''
        grid: mom6-t
        version: enso-daily-native-v1
        frequency: mon
        project: native_cm3
        timerange: 1986/2005
        supplementary_variables:
        - short_name: sftof
          mip: Ofx
          frequency: fx
        - short_name: areacello
          mip: Ofx
          frequency: fx
        additional_datasets:
        - dataset: ACCESS-CM3
      nhf_east_obs:
        short_name: hfds
        mip: Omon
        preprocessor: hf_east
        project: OBS6
        type: reanaly
        tier: 2
        version: v1
        timerange: 1986/2005
        additional_datasets:
        - dataset: TROPFLUX
    scripts:
      plot_script:
        script: /scratch/iq82/rb5533/enso-studio-20261130/feedbacknhf-total/diagnostics/feedback_nhf_metric.py
  nhf_metrics_34:
    description: run for SST NHF metrics level 3 and 4
    variables:
      sst_eqp:
        short_name: ts
        mip: Amon
        preprocessor: sst_eqp_area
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
      nhf_eqp_mod:
        short_name: hfds
        mip: Omon
        preprocessor: nhf_eqp
        exp: cm3-run-27-07-2026-PD-control
        ensemble: ''
        grid: mom6-t
        version: enso-daily-native-v1
        frequency: mon
        project: native_cm3
        timerange: 1986/2005
        supplementary_variables:
        - short_name: sftof
          mip: Ofx
          frequency: fx
        additional_datasets:
        - dataset: ACCESS-CM3
      nhf_eqp_obs:
        short_name: hfds
        mip: Omon
        preprocessor: nhf_eqp
        project: OBS6
        type: reanaly
        tier: 2
        version: v1
        timerange: 1986/2005
        additional_datasets:
        - dataset: TROPFLUX
    scripts:
      plot_34:
        script: /scratch/iq82/rb5533/enso-studio-20261130/feedbacknhf-total/diagnostics/feedback_nhf_lvl3_4.py
datasets: []
```

<!-- {% endraw %} -->
