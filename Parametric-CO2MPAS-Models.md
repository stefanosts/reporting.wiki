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

Both models are "disabled" on Parametric CO2MPAS, and they return zeros as output.

## Inputs

| Name | Units | Source / Comments | Parameter |
| ---- | ----- | ----------------- | --------- |

## Outputs

- **Delta Speeds Clutch / Torque Converter [RPM]** / clutch_tc_speeds_delta 
- **Powers Clutch / Torque Converter [kW]** / clutch_tc_powers 

## Source Code

```
def define_clutch_prediction_model_parametric():

    def no_clutch(X):
        return np.zeros(X.shape[0])

    return no_clutch, (0, 0)

def predict_clutch_speeds_delta(clutch_model, clutch_phases, accelerations):

    delta = np.zeros_like(accelerations, dtype=float)
    X = np.array([accelerations[clutch_phases]]).T
    delta[clutch_phases] = clutch_model(X)

    return delta


def define_torque_converter_model_parametric():
    
    def no_torque_converter(X):
        return np.zeros(X.shape[0])

    return no_torque_converter

def predict_torque_converter_speeds_delta(
        torque_converter_model, accelerations, velocities, gear_box_speeds_in,
        gears):

    X = np.array([accelerations, velocities, gear_box_speeds_in, gears]).T

    return torque_converter_model(X)


def calculate_clutch_TC_powers(
        clutch_tc_speeds_delta, k_factor_curve, gear_box_speeds_in,
        gear_box_powers_in, engine_speeds_out):

    is_not_eng2gb = gear_box_speeds_in >= engine_speeds_out
    speed_out = np.where(is_not_eng2gb, engine_speeds_out, gear_box_speeds_in)
    speed_in = np.where(is_not_eng2gb, gear_box_speeds_in, engine_speeds_out)

    ratios = np.ones_like(gear_box_powers_in, dtype=float)
    b = (speed_in > 0) & (clutch_tc_speeds_delta != 0)
    ratios[b] = speed_out[b] / speed_in[b]

    eff = k_factor_curve(ratios) * ratios
    eff[is_not_eng2gb] = np.nan_to_num(1 / eff[is_not_eng2gb])

    powers = gear_box_powers_in.copy()
    b = eff > 0
    powers[b] = gear_box_powers_in[b] / eff[b]

    return powers
```

***

# Engine Power

## Inputs

| Name | Units | Source / Comments | Parameter |
| ---- | ----- | ----------------- | --------- |
| Engine Capacity | cc | Input | engine_capacity |
| Stroke | mm | Input | engine_stroke |
| Fuel | - | Input | fuel_type |
| Aspiration Method | - | Input | engine_is_turbo |
| Engine Speed | RPM | Calculated by Engine Speed Model | engine_speeds_out |
| Engine Status | - | On/Off - Calculated by Start/Stop Model | on_engine |
| Auxiliaries Power Loss | kW | Default Input | auxiliaries_power_loss |
| Auxiliaries Torque Loss | Nm | Default Input | auxiliaries_torque_loss |
| Idle Speed | RPM | Parametric Calculated Input | idle_engine_speed |
| Nominal Power | kW | Input | engine_max_power |
| Nominal Speed | RPM | Input | engine_max_speed_at_max_power |
| Full Load Curve | table | Default Input | full_load_curve |
| Powers Clutch / Torque Converter | kW | Calculated by Clutch / Torque Converter Model | clutch_tc_powers |
| Alternator Powers Demand | kW | Calculated by Electrics Model | alternator_powers_demand |

## Output

**Engine Power [kW]** / engine_powers_out

## Source Code

```
def calculate_engine_moment_inertia(engine_capacity, fuel_type):

    w = {
        'gasoline': 1,
        'diesel': 2
    }[fuel_type]

    return (0.05 + 0.1 * engine_capacity / 1000.0) * w

def calculate_powers(torques, speeds):
    return torques * speeds * (pi / 30000.0)

def calculate_engine_type(fuel_type, engine_is_turbo):

    engine_type = fuel_type

    if fuel_type == 'gasoline':
        engine_type = 'turbo' if engine_is_turbo else 'natural aspiration'
        engine_type = '%s %s' % (fuel_type, engine_type)

    return engine_type

def select_initial_friction_params(engine_type):

    params = {
        'gasoline turbo': {
                'l': -2.49882, 'l2': -0.0025
        },
        'gasoline natural aspiration': {
                'l': -2.14063, 'l2': -0.00286
        },
        'diesel': {
                'l': -1.55291, 'l2': -0.0076
        }
    }

    return params[engine_type]['l'], params[engine_type]['l2']

def get_engine_motoring_curve(engine_stroke, engine_capacity, friction_params):

    l, l2 = np.array(friction_params) * (engine_capacity / 1200000.0)
    l2 *= (engine_stroke / 30000.0) ** 2

    def dn_limit(engine_speeds):
        return (l2 * engine_speeds * engine_speeds + l) * engine_speeds

    return dn_limit

def define_engine_power_correction_function(
        full_load_curve, engine_motoring_curve, engine_max_power,
        idle_engine_speed, engine_max_speed_at_max_power):

    def engine_power_correction_function(engine_speeds, engine_powers):

        n_norm = (engine_max_speed_at_max_power - idle_engine_speed[0])
        n_norm = (np.asarray(engine_speeds) - idle_engine_speed[0]) / n_norm

        up_limit = full_load_curve(n_norm) * engine_max_power
        dn_limit = engine_motoring_curve(engine_speeds)

        up, dn = up_limit < engine_powers, dn_limit > engine_powers
        
        ul, dl = up_limit, dn_limit
        p = engine_powers
        missing_powers, brake_powers = np.zeros_like(p), np.zeros_like(p)
        missing_powers[up], brake_powers[dn] = p[up] - ul[up], dl[dn] - p[dn]

        return np.where(up, up_limit, np.where(dn, dn_limit, engine_powers)), missing_powers, brake_powers
    
    return engine_power_correction_function

def calculate_engine_powers_out(
        engine_moment_inertia, clutch_tc_powers, engine_speeds_out, on_engine,
        engine_power_correction_function, auxiliaries_power_loss, auxiliaries_power_losses,
        alternator_powers_demand=None):
       
    apl = np.zeros_like(clutch_tc_powers, dtype=float)
    apl[on_engine] += auxiliaries_power_loss
    
    p_on = clutch_tc_powers[on_engine] + auxiliaries_power_losses[on_engine] + apl[on_engine]

    if alternator_powers_demand is not None:
        p_on += np.abs(alternator_powers_demand[on_engine])

    p_on, mp_on, bp_on = engine_power_correction_function(engine_speeds_out[on_engine], p_on)
    
    p = np.zeros_like(clutch_tc_powers, dtype=float)
    p[on_engine] = p_on

    engine_speeds_delta = np.ediff1d(engine_speeds_out, to_end=0)
    engine_powers_on_inertia = engine_moment_inertia / 2000 * (2 * pi / 60) ** 2
    engine_powers_on_inertia *= engine_speeds_delta * engine_speeds_delta
    p += engine_powers_on_inertia

    mp = np.zeros_like(clutch_tc_powers, dtype=float)
    mp[on_engine] = mp_on
    bp = np.zeros_like(clutch_tc_powers, dtype=float)
    bp[on_engine] = bp_on

    return p, mp, bp
```

***

# Electrics Model

## Inputs

| Name | Units | Source / Comments | Parameter |
| ---- | ----- | ----------------- | --------- |
| Alternator Efficiency | - | Parametric Calculated Input | alternator_efficiency |
| Alternator Nominal Voltage | V | Parametric Calculated Input | alternator_nominal_voltage |


| Engine Capacity | cc | Input | engine_capacity |
| Stroke | mm | Input | engine_stroke |
| Fuel | - | Input | fuel_type |
| Aspiration Method | - | Input | engine_is_turbo |
| Engine Speed | RPM | Calculated by Engine Speed Model | engine_speeds_out |
| Engine Status | - | On/Off - Calculated by Start/Stop Model | on_engine |
| Auxiliaries Power Loss | kW | Default Input | auxiliaries_power_loss |
| Auxiliaries Torque Loss | Nm | Default Input | auxiliaries_torque_loss |
| Idle Speed | RPM | Parametric Calculated Input | idle_engine_speed |
| Nominal Power | kW | Input | engine_max_power |
| Nominal Speed | RPM | Input | engine_max_speed_at_max_power |
| Full Load Curve | table | Default Input | full_load_curve |
| Powers Clutch / Torque Converter | kW | Calculated by Clutch / Torque Converter Model | clutch_tc_powers |
| Alternator Powers Demand | kW | Calculated by Electrics Model | alternator_powers_demand |

## Output

**Alternator Powers Demand [kW]** / alternator_powers_demand

## Source Code

```
def calculate_alternator_powers_demand(
        alternator_nominal_voltage, alternator_currents, alternator_efficiency):

    c = alternator_nominal_voltage / (1000.0 * alternator_efficiency)

    return alternator_currents * c
```