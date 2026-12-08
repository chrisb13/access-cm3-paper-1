<!-- {% raw %} -->
# recipe_broader_mjo_precipitation_shared_comparison

ESMValTool recipe that produced the figures for experiment **cm3-run-27-07-2026-PD-control**. [Back to the figures](../recipe_broader_mjo_precipitation_shared_comparison.md).

These figures were made by running ESMValTool outside mkfigs; mkfigs only collected and published them.

| | |
|---|---|
| Recipe | `cm3/broader/recipe_broader_mjo_precipitation_shared_comparison.yml` |
| Run | ESMValTool Studio block *CM3 · PD control* (PD control · December campaign) |
| Run started | 2026-12-04 09:15 UTC |
| ESMValTool exit status | 0 (passed) |
| Run directory (Gadi) | `/g/data/zv30/esmvaltool-results/studio-6e1942970b0f12e6/items/13/output/recipe_20261204_091504` |
| Plots | 3 |
| ESMValCore | 2.15.0 |
| ESMValTool | 2.15.0 |
| access_moppy | 1.8.5 |

> Experiment: cm3-run-27-07-2026-PD-control. Existing December campaign outputs. Shared comparison jobs are labelled and linked into each participating experiment; their figures may include the other experiments. These links do not represent additional computation. Passed means ESMValTool exited with code 0; it does not establish scientific correctness. Supplementary corrected plots remain in the separate history entry.

**Provenance:** [recipe_broader_mjo_precipitation_shared_comparison_provenance.zip](../../../../assets/experiments/cm3-run-27-07-2026-PD-control/recipe_broader_mjo_precipitation_shared_comparison_provenance.zip) holds this run's filled recipe, ESMValTool's per-plot provenance (`*_provenance.xml`) and citations (`*_citation.bibtex`), its main log and the diagnostic source code.

## Diagnostic scripts

| Diagnostic | Script | sha256 |
|---|---|---|
| `mjo_hovmoeller/main` | `custom/extra-diagnostics/mjo-provenance-v2/mjo_hovmoeller.py` | `f655368b5113` |

## Recipe

ESMValTool's resolved copy of the recipe (`*_filled.yml`), i.e. what actually ran.

```yaml
documentation:
  title: "Madden-Julian Oscillation precipitation Hovm\xF6ller diagnostic"
  description: "Compute lagged regressions of 20-100 day filtered tropical\nprecipitation\
    \ against a precipitation index averaged over\n80-100E and 15S-15N.\n ACCESS-CM3\
    \ PD/PI controls and ERA-Interim, 1986-2005. Control time labels do not imply\
    \ historical forcing. Original MJO diagnostic author: Jurij Schoenfeld. Romain\
    \ Beucher is credited for this native-ACCESS recipe adaptation because the installed\
    \ ESMValTool author registry predates the original author tag."
  authors:
  - beucher_romain
  maintainer:
  - schlund_manuel
  references:
  - hannah20james
  projects:
  - esmval
preprocessors:
  mjo_precip:
    extract_region:
      start_longitude: 0.0
      end_longitude: 360.0
      start_latitude: -15.0
      end_latitude: 15.0
    regrid:
      target_grid: 2.5x2.5
      scheme: linear
    meridional_statistics:
      operator: mean
    daily_statistics:
      operator: mean
    anomalies:
      period: day
    convert_units:
      units: mm day-1
  default: {}
diagnostics:
  mjo_hovmoeller:
    themes:
    - phys
    - clouds
    realms:
    - atmos
    variables:
      pr:
        mip: day
        preprocessor: mjo_precip
        timerange: 1986/2005
    scripts:
      main:
        script: /scratch/iq82/rb5533/cm3-evaluation-20261204/extra-diagnostics/mjo-provenance-v2/mjo_hovmoeller.py
        reference_longitudes:
        - 80.0
        - 100.0
        low_period: 20
        high_period: 100
        lanczos_weights: 91
        max_lag: 25
        longitude_limits:
        - 0.0
        - 360.0
        contour_levels: 21
        colormap: RdYlBu
        plot_title: "MJO precipitation Hovm\xF6ller diagram"
        colorbar_label: Precipitation regression (mm day-1)
        vmax: null
datasets:
- dataset: ACCESS-CM3
  exp: cm3-run-27-07-2026-PD-control
  ensemble: ''
  grid: um-native
  version: campaign-extended-v2
  project: native_cm3
  alias: ACCESS-CM3-PD
- dataset: ACCESS-CM3
  exp: cm3-run-27-07-2026-PI-control
  ensemble: ''
  grid: um-native
  version: campaign-extended-v2
  project: native_cm3
  alias: ACCESS-CM3-PI
- dataset: ERA-Interim
  project: OBS6
  type: reanaly
  version: '1'
  tier: 3
  alias: ERA-Interim
```

<!-- {% endraw %} -->
