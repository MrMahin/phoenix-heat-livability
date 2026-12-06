# Phoenix Heat Livability

This repository applies the physiological heat survivability and liveability framework developed by Vanos et al. (2023) to evaluate heat conditions under Control (`Ctrl`) and urban greening (`Green`) scenarios in Phoenix, Arizona.

Rather than assessing the effect of greening using air temperature alone, the analysis combines multiple environmental conditions with a human heat-balance framework to estimate **maximum sustainable physical activity (`Mmax_MET`)** under extreme heat.

## Objective

The analysis evaluates how modeled urban greening influences physiologically based heat liveability across census tracts in Phoenix.

The primary comparison is:

**Control heatwave environment → physiological liveability**

versus

**Green heatwave environment → physiological liveability**

The change in maximum sustainable activity is calculated as:

```text
dMmax_MET = Mmax_MET_green - Mmax_MET_ctrl
```

Therefore:

- `dMmax_MET > 0` indicates improved heat liveability under the Green scenario.
- `dMmax_MET < 0` indicates reduced heat liveability under the Green scenario.
- Values near zero indicate little modeled change.

## Physiological Liveability Framework

The physiological model used in this project is based on the framework developed by Vanos et al. (2023). This repository does not introduce the original liveability model; rather, it applies the published framework to Phoenix-specific environmental scenarios.

The framework uses human heat-balance principles to determine whether environmental conditions allow the body to dissipate sufficient metabolic heat.

The primary liveability outcome, `Mmax_MET`, represents the maximum sustainable metabolic activity that can be performed without uncompensable heat stress under the modeled steady-state environmental conditions.

Higher `Mmax_MET` values therefore indicate that greater levels of physical activity can be sustained while maintaining heat balance.

## Environmental Inputs

Environmental conditions are provided at the census-tract level for both the Control and Green scenarios.

The model uses:

| Variable | Description | Unit |
|---|---|---|
| `Ta_C` | 2-m air temperature | °C |
| `Tr_C` | Mean radiant temperature (MRT) | °C |
| `PB_kPa` | Barometric pressure | kPa |
| `Pv_kPa` | Water vapor pressure | kPa |
| `Av_ms` | Wind speed magnitude | m/s |

These variables allow the analysis to capture multiple pathways through which changes to the urban environment may influence human heat balance.

## Human Profile

The same standardized human profile is applied to every census tract and both scenarios.

Holding physiological assumptions constant means that differences between the Control and Green results are attributable to changes in modeled environmental conditions rather than differences in individual characteristics.

The profile includes assumptions related to:

- body mass and height
- skin temperature
- clothing insulation
- evaporative clothing resistance
- heat acclimation
- maximum sweat rate
- exposure duration
- resting metabolic rate

The exact parameters used in the analysis are included in the `human_profile_used` sheet of the output workbook.

## Model Calculations

For each census tract and scenario, the workflow evaluates major components of human heat exchange, including:

1. Convective and radiative heat transfer
2. Operative temperature
3. Dry heat exchange
4. Respiratory heat exchange
5. Required evaporative heat loss (`Ereq_W`)
6. Environmental and physiological limits on evaporation
7. Limiting maximum evaporative capacity (`Emax_lim_W`)
8. Evaporative heat-loss margin (`margin_W`)
9. Heat survivability
10. Maximum sustainable metabolic activity (`Mmax_MET`)

The evaporative heat-loss margin is calculated as:

```text
margin_W = Emax_lim_W - Ereq_W
```

## Output

The primary output is:

```text
outputs/phoenix_livability_ctrl_vs_green_final.xlsx
```

The workbook contains three sheets:

### `wide_ctrl_vs_green`

Contains census-tract environmental conditions and physiological model outputs for both scenarios.

Control variables use the suffix:

```text
_ctrl
```

Green scenario variables use:

```text
_green
```

The table also includes:

- `dMmax_MET` — absolute change in maximum sustainable activity between Green and Control
- `pct_change_Mmax` — percentage change in maximum sustainable activity relative to Control

### `human_profile_used`

Documents the physiological assumptions used in the model.

### `data_dictionary`

Provides definitions and interpretations of the major model variables and outputs.


## Reference

**Vanos, J., Guzman-Echavarria, G., Baldwin, J. W., Bongers, C., Ebi, K. L., & Jay, O. (2023).** A physiological approach for assessing human survivability and liveability to heat in a changing climate. *Nature Communications, 14*, 7653. https://doi.org/10.1038/s41467-023-43121-5

