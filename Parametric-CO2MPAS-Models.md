# Engine Speed

## Inputs

| Name | Units | Source / Comments | Parameter |
| ---- | ----- | ----------------- | --------- |
| Engine Status | - | On/Off - Calculated by Start/Stop Model | on_engine |
| Idle Speed | RPM | Parametric Calculated Input | idle_engine_speed |
| Delta Speeds Cold | RPM | Calculated by Cold Start Model | colt_start_speeds_delta |
| Delta Speeds Clutch / Torque Converter | RPM | Calculated by Clutch / Torque Converter Model | clutch_tc_speeds_delta |
| Gearbox Speeds In | RPM | Calculated by Gearbox Model | gear_box_speeds_in |

## Output

**Engine Speed [RPM]** / engine_speeds_out

## Source Code

```

```

***

# Start/Stop Model

## Inputs

| Name | Units | Source / Comments | Parameter |
| ---- | ----- | ----------------- | --------- |
| Engine Status | - | On/Off - Calculated by Start/Stop Model | on_engine |

## Output

**Engine Status [-]** / on_engine

***

# Clutch Model / Torque Converter Model

## Inputs

| Name | Units | Source / Comments | Parameter |
| ---- | ----- | ----------------- | --------- |
| Engine Status | - | On/Off - Calculated by Start/Stop Model | on_engine |

## Output

**Engine Status [-]** / on_engine

***
## Engine Power

