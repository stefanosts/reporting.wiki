The table bellow summarizes all inputs of Parametric CO2MPAS.

| Name | Model Parameter | Values | Units | Comments |
| ---- | --------------- | ------ | ----- | -------- |
| Engine Capacity | engine_capacity | | | | 
| Fuel | fuel_type | | | |
| Nominal Power | engine_max_power | | | |
| Nominal Speed | engine_max_speed_at_max_power | | | |
| Max Speed | engine_max_speed | | Function of Nominal Speed | | 
| Nominal Torque | engine_max_torque | | | |
| Stroke | engine_stroke | | | |
| Fuel Heating Value | engine_fuel_lower_heating_value | | Function of Fuel | |
| Fuel Carbon Content | fuel_carbon_content | | Function of Fuel | |
| Idle Fuel Consumption | engine_idle_fuel_consumption | | Function of Capacity | |
| Idle Speed | idle_engine_speed_median | | Function of Capacity | |
| Aspiration Method | engine_is_turbo | Turbo or Natural Aspiration | Turbo concerns all charging technologies | |
| Start Stop Technology | has_start_stop | Yes or No | | |
| Dynamic Rolling Radius | r_dynamic | | | |
| Wheel Drive | n_wheel_drive | 2WD or 4WD | | |
| Reference Mass | vehicle_mass | | | |
| Road Loads | f0, f1, f2 | F0, F1, F2 | | |
| Engine Parameters | co2_params | a, b, c, a2, b2, l, l2, t, trg - Function of Max Power, Capacity, Engine Type | |
| Gear Box Ratios | gear_box_ratios | | | |
| Final Drive Ratio | final_drive_ratio | | | |
| Electric Loads | electric_load | | Engine ON/OFF, Function of Capacity | |
| Alternator Nominal Power | alternator_nominal_power | | Average of Measured Cars | |
| Alternator Efficiency | alternator_efficiency | | Average of Measured Cars | |
| Alternator Nominal Voltage | alternator_nominal_voltage | | Average of Measured Cars | |
| Alternator Charging Currents | alternator_charging_currents | | Alternator ON/OFF & BERS - Function of Alternator Specs | |
| Battery Capacity | battery_capacity | | Function of Capacity | |
| Speed Velocity Ratios | stv | | Function of Final Drive, Gear Box Ratios, Dynamic Rolling Radius | |
| AT Gear Box Models | CMV & MVL | | CMV & MVL | |
| Gear Box Type | gear_box_type | manual or automatic | | |
| Energy Recuperation System | has_energy_recuperation | 1 | | |
| Starting State of Charge | initial_state_of_charge | 80% | 99% when running NEDC | |
| Starting Temperature | initial_temperature | 23 | 25 when running NEDC | |
| Cycle Type | cycle_type | WLTP or NEDC | | |
| Start Stop Activation Time | start_stop_activation_time | | Function of Capacity | |
| Delta Speed Cold | delta_speed_cold | 50 | RPM | |
| Balance State of Charge | state_of_charge_balance | 80% | | |
| Balance Window State of Charge | state_of_charge_balance_window | 1% | | |
| Max Battery Charging Current | max_battery_charging_current | | | Function of Capacity |
| Starting Current Demand | start_demand | | | Function of Capacity |
| Engine Thermostat Temperature | engine_thermostat_temperature | | oC | From Engine Parameters |
| Max Engine Temperature | temperature_max | | oC | Thermostat Temperature + 10oC |
| Temperature Threshold | temperature_threshold | | oC | Thermostat Temperature - 5oC |
| Temperature Increase when Engine is Off | temperature_increase_when_engine_off | 0 | oC | |
| Coolant Flow | engine_coolant_flow | 0.008 | | |
| Coolant Constant | engine_coolant_constant | 0.4 | | |
| Heat to Engine Ratio | heat_to_engine | 0.35 | - | |
| Eco Mode for ATs | eco_mode | True | | |
| Air Density | air_density | 1.2 | | |
| Auxiliaries Torque Loss | auxiliaries_torque_loss | 0.5 | Nm | |
| Constant Angle Slope | angle_slope | 0 | radians | |
| Velocity Profile | times, velocities, gears | | | |
| Unladen Mass | unladen_mass | | kg | |
| Mass in Running Order | running_order_mass | | kg | |
