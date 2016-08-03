The present section provides a short description of the **_parametric CO2MPAS model_**, which can be found [here](https://github.com/stefanosts/co2mpas/tree/parametric).

The **_parametric CO2MPAS model_** is based on the **v1.1.1 version of CO2MPAS** (_commit:_ [113b09b](https://github.com/JRCSTU/co2mpas/commit/113b09b23d1865aec74676eaf68d510e3009e159)), while the main differences between the two models are described bellow.

In the purpose section the reasoning behind the development of this tool is given, while on the methodology section the tool is described highlighting the differences among the two models, the Parametric CO2MPAS model and the Official CO2MPAS model. Last, on the results section, the validation of the tool towards a pool of measured cars is presented. 

# Purpose

The main purpose of the present exercise is the development of a vehicle / fleet simulation tool which will be able to simulate, with a good accuracy, **fuel consumption and CO2 emissions from fleets**, both under **real life and test conditions**. The tool should be able to capture the effects of various scenarios - e.g. technology penetration scenarios, fleet composition scenarios, etc -, both qualitatively and quantitatively.

Parametric CO2MPAS builds on the [Official CO2MPAS Model](https://co2mpas.io/), which allows the back-translation of a WLTP test to the equivalent NEDC CO2 emission value. Several studies describe the Official CO2MPAS Model, a few are provided here:

- ...
- ...

The current exercise targets the expansion of the official tool's functionalities, mainly adding the capability of running simulations only with "parametric" - e.g. not arrays - input data, and thus by-passing the calibration steps. A detailed explanation of the previous, along with the definition of the additional inputs required to achieve that, is presented bellow. 

# Methodology

## Main Structure of the Tool

## Differences in the Sub-Models as compared to the Official CO2MPAS Tool

## Input Data

Bellow a table including all input data required is provided. 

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





 
--> Provide some functions on the additional activities section / Provide details based on the ipython notebook

### Road Loads
--> Provide the link to the relevant section

# Results

A pool of X cars is used for the calibration / validation of the tool. The main characteristics of those cars are provided in the table bellow, while several additional data which are calibrated by the Official CO2MPAS tool are known.

--> Provide a table with the cars.

Bellow the various calibration / validation steps of the tool are described, along with the their main results and a short discussion. 

--> Build an ipython for the analysis of the various steps / of the _run_database_measured_cars_results.xlsx

## Running the Tool with the Full Set of Input Parameters

The target of this step is to evaluate the error / the accuracy of the tool when the **different submodels & functions** - as compared with the Official Tool - are used. 

In order to achieve that the complete set of parameters used by the tool are provided as an input - those parameters are defined after the simulation, calibration and prediction, of the pool of vehicles with the Official CO2MPAS Tool.

## Running the Tool with the Main Set of Input Parameters plus the Road Loads

At a second step, only the main set of parameters are used as an input, in addition with the road loads. This step targets the definition of the error introduced when the additional parameters of the Parametric Model are calculated as defined above, excluding the effect of the road loads definition.

## Running the Tool with the Main Set of Input Parameters

The third step of the validation, target the evaluation of the full error introduced when road loads are also calculated as defined above. 

This step constitutes also the main validation of the new Parametric Tool as a complete and independent tool.

## Validation using Real Trips Data

--> Link to the relevant section

## Summary

