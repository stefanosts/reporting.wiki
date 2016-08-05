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
def calculate_engine_speeds_out_hot(
        gear_box_speeds_in, on_engine, idle_engine_speed):

    s = gear_box_speeds_in.copy()

    s[np.logical_not(on_engine)] = 0

    s[on_engine & (s < idle_engine_speed[0])] = idle_engine_speed[0]

    return s

def calculate_engine_speeds_out(
        on_engine, idle_engine_speed, engine_speeds_out_hot, *delta_speeds):

    speeds = engine_speeds_out_hot.copy()
    s = speeds[on_engine]
    for delta in delta_speeds:
        s += delta[on_engine]

    dn = idle_engine_speed[0]

    s[s < dn] = dn

    speeds[on_engine] = s

    return speeds
```

***

# Start/Stop Model

## Inputs

| Name | Units | Source / Comments | Parameter |
| ---- | ----- | ----------------- | --------- |
| Start Stop Technology | - | Input | has_start_stop |
| Start Stop Activation Time | sec | Parametric Calculated Input | start_stop_activation_time |
| Velocity Profile | km/hr, sec | Input | velocities, times |
| Acceleration | m/sec2 | Calculated by Vehicle Model | accelerations |
| Gear-shifting | - | Calculated by Gearbox Model | gears |
| Gearbox Type | - | Input | gear_box_type |

## Output

**Engine Status [-]** / on_engine

## Source Code

```
def define_start_stop_model_parametric(
        has_start_stop, start_stop_activation_time):

    sst = start_stop_activation_time

    def model(times, velocities, accelerations):
        status = np.ones(shape=times.shape, dtype=int)
        
        b = (velocities < VEL_EPS) & (abs(accelerations) < ACC_EPS)
        b &= (times > sst)

        if has_start_stop: status[b] = 0
            
        return status

    return model

def predict_on_engine_parametric(model, times, velocities, 
                      accelerations, gears, gear_box_type):

    on_engine = model(times, velocities, accelerations)
    on_engine = np.array(on_engine, dtype=int)

    if gear_box_type == 'manual':
        on_engine[gears > 0] = 1

    on_engine = clear_fluctuations(times, on_engine, TIME_WINDOW)

    return np.array(on_engine, dtype=bool)
```

***

# Cold Start Model

## Inputs

| Name | Units | Source / Comments | Parameter |
| ---- | ----- | ----------------- | --------- |
| Delta Speed Cold | RPM | Default Input | delta_speed_cold |
| Idle Speed | RPM | Parametric Calculated Input | idle_engine_speed |
| Gearbox Speeds In | RPM | Calculated by Gearbox Model | gear_box_speeds_in |
| Engine Status | - | On/Off - Calculated by Start/Stop Model | on_engine |
| Engine Coolant Temperatures | oC | Calculated by Thermal Model | engine_coolant_temperatures |

## Output

**Delta Speeds Cold [RPM]** / cold_start_speeds_delta

## Source Code

```
def define_cold_start_speed_model_parametric(idle_engine_speed, delta_speed_cold):

    ds, idle = delta_speed_cold, idle_engine_speed[0]

    def model(speeds, on_engine, engine_coolant_temperatures):
        add_speeds = np.zeros_like(speeds, dtype=float)

        b = (engine_coolant_temperatures < 30.0) & on_engine
        s =  ds * (30.0 - engine_coolant_temperatures[b])
        add_speeds[b] = np.where(speeds[b] < s + idle, s, add_speeds[b])

        return add_speeds

    return model

def calculate_engine_speeds_out_hot(
        gear_box_speeds_in, on_engine, idle_engine_speed):

    s = gear_box_speeds_in.copy()

    s[np.logical_not(on_engine)] = 0

    s[on_engine & (s < idle_engine_speed[0])] = idle_engine_speed[0]

    return s

def calculate_cold_start_speeds_delta(
        cold_start_speed_model, engine_speeds_out_hot, on_engine,
        engine_coolant_temperatures):

    delta_speeds = cold_start_speed_model(
        engine_speeds_out_hot, on_engine, engine_coolant_temperatures)

    return delta_speeds
```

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

