The tables bellow summarize the main inputs / parameters used by Parametric CO2MPAS.

# Raw Input Parameters

| Name | Values | Units | Comments | Parameter | 
| ---- | ------ | ----- | -------- | --------- | 
| Aspiration Method | Turbo or Natural Aspiration | - | Turbo concerns all charging technologies | engine_is_turbo |
| Cycle Type | WLTP or NEDC | - | | cycle_type |
| Dynamic Rolling Radius | | mm | | r_dynamic |
| Engine Capacity | | cc | | engine_capacity | 
| Final Drive Ratio | | - | | final_drive_ratio |
| Fuel | | - | | fuel_type |
| Gear Box Ratios | | - | | gear_box_ratios |
| Gear Box Type | manual or automatic | - | | gear_box_type |
| Mass in Running Order | | kg | | running_order_mass |
| Nominal Power | | kW | | engine_max_power |
| Nominal Speed | | RPM | | engine_max_speed_at_max_power |
| Nominal Torque | | Nm | | engine_max_torque |
| Reference Mass | | kg | | vehicle_mass |
| Start Stop Technology | | - | | has_start_stop |
| Stroke | | mm | | engine_stroke |
| Unladen Mass | | kg | | unladen_mass |
| Velocity Profile | | km/hr, sec, - | Velocity, Time, Gears | times, velocities, gears |
| Wheel Drive | 2WD or 4WD | - | | n_wheel_drive |

<br><br><br>

# Default Parameters

| Name | Values | Units | Comments | Parameter | 
| ---- | ------ | ----- | -------- | --------- | 
| Air Density | 1.2 | kg/m3 | | air_density |
| Auxiliaries Torque Loss | 0.5 | Nm | | auxiliaries_torque_loss |
| Balance State of Charge | 80 | % | | state_of_charge_balance |
| Balance Window State of Charge | 1 | % | | state_of_charge_balance_window |
| Constant Angle Slope | 0 | radians | | angle_slope |
| Coolant Constant | 0.4 | - | | engine_coolant_constant |
| Coolant Flow | 0.008 | - | | engine_coolant_flow |
| Delta Speed Cold | 50 | RPM | | delta_speed_cold |
| Eco Mode for ATs | True | - | | eco_mode |
| Energy Recuperation System | 1 | - | | has_energy_recuperation |
| Heat to Engine Ratio | 0.35 | - | | heat_to_engine |
| Starting State of Charge | 80 | % | 99% when running NEDC | initial_state_of_charge |
| Starting Temperature | 23 | oC | 25 when running NEDC | initial_temperature |
| Temperature Increase when Engine is Off | 0 | oC | | temperature_increase_when_engine_off |

<br><br><br>

# Calculated / Derived Parameters

The table bellow summarizes the parameters which are calculated from the pool of measured cars / based on empirical formulas before being used to the model. 

Immediately after the table, the functions for the calculation of the main of those parameters are provided along with some comments. 

| Name | Values | Units | Comments | Parameter | 
| ---- | ------ | ----- | -------- | --------- | 
| Alternator Charging Currents | | A | Alternator ON/OFF & BERS - Function of Alternator Specs | alternator_charging_currents |
| Alternator Efficiency | | - | Average of Measured Cars | alternator_efficiency |
| Alternator Nominal Power | | kW | Average of Measured Cars | alternator_nominal_power |
| Alternator Nominal Voltage | | V | Average of Measured Cars | alternator_nominal_voltage |
| AT Gear Box Models | | - | Function of Average of Measured Cars and STV | CMV & MVL |
| Battery Capacity | | Ah | Function of Capacity | battery_capacity |
| Electric Loads | | kW | Engine ON/OFF, Function of Capacity | electric_load |
| Engine Parameters | | - | a, b, c, a2, b2, l, l2, t, trg - Function of Max Power, Capacity, Engine Type | co2_params |
| Engine Thermostat Temperature | | oC | From Engine Parameters | engine_thermostat_temperature |
| Fuel Carbon Content | | gCO2/gFuel | Function of Fuel | fuel_carbon_content |
| Fuel Heating Value | | kJ/kg | Function of Fuel | engine_fuel_lower_heating_value |
| Idle Fuel Consumption | | gr/sec | Function of Capacity | engine_idle_fuel_consumption |
| Idle Speed | | RPM | Function of Capacity | idle_engine_speed_median |
| Max Battery Charging Current | | A | Function of Capacity | max_battery_charging_current |
| Max Engine Temperature | | oC | Thermostat Temperature + 10oC | temperature_max |
| Max Speed | | RPM | Function of Nominal Speed | engine_max_speed | 
| Road Loads | | - | F0, F1, F2, Calculates as Specified in the Relevant Section | f0, f1, f2 |
| Speed Velocity Ratios | | - | Function of Final Drive, Gear Box Ratios, Dynamic Rolling Radius | stv |
| Starting Current Demand | | A | Function of Capacity | start_demand |
| Start Stop Activation Time | | sec | Function of Capacity | start_stop_activation_time |
| Temperature Threshold | | oC | Thermostat Temperature - 5oC | temperature_threshold |

<br>

## Functions

### Engine Parameters

Engine parameters are calculated based on the engine type from the empirical function bellow.

@GEORGE WE NEED TO DEVELOP THAT. PLEASE PROVIDE SOME INFO TO ADD.

```
def get_co2_params_new(max_power, capacity, eng_type):
    
    params = {
        'gasoline turbo': {
                'a': 0.8882*max_power/capacity+0.377,
                'b': -0.17988*(0.882*max_power/capacity+0.377)+0.0899,
                'c': -0.06492*(-0.17988*(0.882*max_power/capacity+0.377)+0.0899)+0.000117,
                'a2': -0.00266,
                'b2': 0,
                'l': -2.49882,
                'l2': -0.0025,
                't':2.7,
                'trg': 85.,
                },
        'gasoline natural aspiration': {
                'a': 0.8882*max_power/capacity+0.377,
                'b': -0.17988*(0.882*max_power/capacity+0.377)+0.0899,
                'c': -0.06492*(-0.17988*(0.882*max_power/capacity+0.377)+0.0899)+0.000117,
                'a2': -0.00385,
                'b2': 0,
                'l': -2.14063,
                'l2': -0.00286,
                't': 2.7,
                'trg': 85.,
                },
        'diesel': {
                'a': -0.0005*max_power+0.438451,
                'b': -0.26503*(-0.0005*max_power+0.43845)+0.12675,
                'c': -0.08528*(-0.26503*(-0.0005*max_power+0.43845)+0.12675)+0.0003,
                'a2': -0.0012,
                'b2': 0,
                'l': -1.55291,
                'l2': -0.0076,
                't': 2.7,
                'trg': 85.,
                }
        }
    
    return params[eng_type]
```

###
### AT Models
