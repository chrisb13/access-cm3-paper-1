<!-- {% raw %} -->
# recipe_enso_ref_basicclimatology

ESMValTool recipe that produced the figures for experiment **cm3-run-27-07-2026-PD-control**. [Back to the figures](../recipe_enso_ref_basicclimatology.md).

These figures were made by running ESMValTool outside mkfigs; mkfigs only collected and published them.

| | |
|---|---|
| Recipe | `enso/recipe_enso_ref_basicclimatology.yml` |
| Run | ESMValTool Studio block *CM3 · PD control* (PD control · December campaign) |
| Run started | 2026-12-04 12:51 UTC |
| ESMValTool exit status | 0 (passed) |
| Run directory (Gadi) | `/g/data/zv30/esmvaltool-results/studio-6e1942970b0f12e6/items/7/output/recipe_20261204_125130` |
| Plots | 14 |
| ESMValCore | 2.15.0 |
| ESMValTool | 2.15.0 |
| access_moppy | 1.8.5 |

> Experiment: cm3-run-27-07-2026-PD-control. Existing December campaign outputs. Shared comparison jobs are labelled and linked into each participating experiment; their figures may include the other experiments. These links do not represent additional computation. Passed means ESMValTool exited with code 0; it does not establish scientific correctness. Supplementary corrected plots remain in the separate history entry.

**Provenance:** [recipe_enso_ref_basicclimatology_provenance.zip](../../../../assets/experiments/cm3-run-27-07-2026-PD-control/recipe_enso_ref_basicclimatology_provenance.zip) holds this run's filled recipe, ESMValTool's per-plot provenance (`*_provenance.xml`) and citations (`*_citation.bibtex`), its main log and the diagnostic source code.

## Diagnostic scripts

| Diagnostic | Script | sha256 |
|---|---|---|
| `diagnostic_metrics/plot_script` | `custom/diagnostics/climatology_diagnostic1.py` | `b85c8b0d4939` |
| `diagnostic_divedowns/plotlevel2_script` | `custom/diagnostics/climatology_diagnosticlevel2.py` | `3ccdf2e9a67b` |
| `diagnostic_divedowns/plotlevel3_script` | `custom/diagnostics/climatology_diagnosticlevel3.py` | `c8b988c08f50` |

## Recipe

ESMValTool's resolved copy of the recipe (`*_filled.yml`), i.e. what actually ran.

```yaml
documentation:
  description: ENSO CLIVAR metrics by Yann Planton, background climatology for REF
    Native ACCESS-CM3 present-day control cm3-run-27-07-2026-PD-control, model years
    1986-2005 versus reference calendar years 1986-2005; not historical forcing. This
    REF configuration preserves its distinct observed products and preprocessing,
    using MOPPy native inputs. Native SST is CMORised as daily Oday.tos by the frozen
    daily-native-v1 adapter. Every SST profile explicitly begins monthly_statistics(mean,
    mdtol=0), preserving complete-month strict missing-data handling; already-monthly
    references retain their monthly values. The model uses its exact native wet mask
    when land masking is requested.
  title: CM3 ENSO ref_basicclimatology | cm3-run-27-07-2026-PD-control | 1986-2005
  authors:
  - chun_felicity
  - beucher_romain
  - planton_yann
  maintainer:
  - chun_felicity
preprocessors:
  base_bias:
    custom_order: true
    mask_landsea:
      mask_out: land
    climate_statistics:
      operator: mean
      period: full
    regrid:
      target_grid: 1x1
      scheme: linear
    extract_region:
      start_longitude: 210.0
      end_longitude: 270.0
      start_latitude: -15.0
      end_latitude: 15.0
  base_bias_sea:
    custom_order: true
    climate_statistics:
      operator: mean
      period: full
    regrid:
      target_grid: 1x1
      scheme: linear
    extract_region:
      start_longitude: 210.0
      end_longitude: 270.0
      start_latitude: -15.0
      end_latitude: 15.0
  ITCZ_bias:
    custom_order: true
    mask_landsea:
      mask_out: land
    climate_statistics:
      operator: mean
      period: full
    regrid:
      target_grid: 1x1
      scheme: linear
    extract_region:
      start_longitude: 210.0
      end_longitude: 270.0
      start_latitude: -15.0
      end_latitude: 15.0
    convert_units:
      units: mm/day
    zonal_statistics:
      operator: mean
  eq_bias:
    custom_order: true
    mask_landsea:
      mask_out: land
    climate_statistics:
      operator: mean
      period: full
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
  eq_bias_sea:
    custom_order: true
    monthly_statistics:
      operator: mean
      mdtol: 0
    climate_statistics:
      operator: mean
      period: full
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
  base_cycle:
    custom_order: true
    mask_landsea:
      mask_out: land
    climate_statistics:
      operator: mean
      period: monthly
    regrid:
      target_grid: 1x1
      scheme: linear
    extract_region:
      start_longitude: 210.0
      end_longitude: 270.0
      start_latitude: -15.0
      end_latitude: 15.0
  ITCZ_sea_cycle:
    custom_order: true
    mask_landsea:
      mask_out: land
    climate_statistics:
      operator: mean
      period: monthly
    regrid:
      target_grid: 1x1
      scheme: linear
    extract_region:
      start_longitude: 210.0
      end_longitude: 270.0
      start_latitude: -15.0
      end_latitude: 15.0
    convert_units:
      units: mm/day
  eq_sea_cycle:
    custom_order: true
    mask_landsea:
      mask_out: land
    climate_statistics:
      operator: mean
      period: monthly
    regrid:
      target_grid: 1x1
      scheme: linear
    extract_region:
      start_longitude: 150.0
      end_longitude: 270.0
      start_latitude: -5.0
      end_latitude: 5.0
  eq_sea_cycle_tos:
    custom_order: true
    monthly_statistics:
      operator: mean
      mdtol: 0
    climate_statistics:
      operator: mean
      period: monthly
    regrid:
      target_grid: 1x1
      scheme: linear
    extract_region:
      start_longitude: 150.0
      end_longitude: 270.0
      start_latitude: -5.0
      end_latitude: 5.0
  map_bias_level2:
    custom_order: true
    mask_landsea:
      mask_out: land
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
  map_bias_level2_sea:
    custom_order: true
    monthly_statistics:
      operator: mean
      mdtol: 0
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
    mask_landsea:
      mask_out: land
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
    description: run preprocessors on variables for background climatology metrics
    variables:
      pr_double:
        short_name: pr
        preprocessor: ITCZ_bias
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
        - dataset: GPCP-V3.3
          project: obs4MIPs
          tier: 1
      eq_pr_bias:
        short_name: pr
        preprocessor: eq_bias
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
        - dataset: GPCP-V3.3
          project: obs4MIPs
          tier: 1
      eq_sst_bias:
        short_name: tos
        preprocessor: eq_bias_sea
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
        - mip: Omon
          dataset: TROPFLUX
          version: v2
          project: OBS6
          type: reanaly
          tier: 2
      eq_tauu_bias:
        short_name: tauu
        preprocessor: eq_bias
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
        - dataset: TROPFLUX
          version: v2
          project: OBS6
          type: reanaly
          tier: 2
      pr_double_seacycle:
        short_name: pr
        preprocessor: ITCZ_sea_cycle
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
        - dataset: GPCP-V3.3
          project: obs4MIPs
          tier: 1
      eq_pr_seacycle:
        short_name: pr
        preprocessor: eq_sea_cycle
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
        - dataset: GPCP-V3.3
          project: obs4MIPs
          tier: 1
      eq_sst_seacycle:
        short_name: tos
        preprocessor: eq_sea_cycle_tos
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
        - mip: Omon
          dataset: TROPFLUX
          version: v2
          project: OBS6
          type: reanaly
          tier: 2
      eq_tauu_seacycle:
        short_name: tauu
        preprocessor: eq_sea_cycle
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
        - dataset: TROPFLUX
          version: v2
          project: OBS6
          type: reanaly
          tier: 2
    scripts:
      plot_script:
        script: /scratch/iq82/rb5533/cm3-evaluation-20261204/diagnostics/climatology_diagnostic1.py
  diagnostic_divedowns:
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
        - dataset: GPCP-V3.3
          project: obs4MIPs
          tier: 1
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
        - dataset: GPCP-V3.3
          project: obs4MIPs
          tier: 1
      sst_bias:
        short_name: tos
        preprocessor: map_bias_level2_sea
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
        - mip: Omon
          dataset: TROPFLUX
          version: v2
          project: OBS6
          type: reanaly
          tier: 2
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
        - dataset: TROPFLUX
          version: v2
          project: OBS6
          type: reanaly
          tier: 2
    scripts:
      plotlevel2_script:
        script: /scratch/iq82/rb5533/cm3-evaluation-20261204/diagnostics/climatology_diagnosticlevel2.py
      plotlevel3_script:
        script: /scratch/iq82/rb5533/cm3-evaluation-20261204/diagnostics/climatology_diagnosticlevel3.py
datasets: []
```

<!-- {% endraw %} -->
