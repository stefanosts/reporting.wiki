The present section describes the validation of [Parametric CO2MPAS](https://github.com/stefanosts/reporting/wiki/Parametric-CO2MPAS-Model) using data of real trips measured for a pool of known cars.

For each car several keys characteristics are available: _model, fuel, capacity, power, torque, gearbox type, tyres, reported emissions, max velocity, and masses_. Additionally, for every trip and for each repetition of the same trip, data are recorded in a frequency of 1 Hz. Among others, the ones used for the Parametric CO2MPAS validation include _velocity, engine speed, engine temperature, CO2 emissions, altitude, etc._.

In order to respect the sensitivity and confidentiality of the data **no data are given here**. 

#Purpose

This exercise allows the validation of Parametric CO2MPAS "series results" as compared to data measured on the road. More specifically, when providing the velocity profile an assessment is performed on the calculation of the engine speed, the engine temperature and then the fuel consumption / CO2 emissions.

On top of that, the present exercise allows for a first estimation of the validity and potential of Parametric CO2MPAS when used for the estimation of real life CO2 emissions and fuel consumption.

#Methodology

Initially, since not all data required to run Parametric CO2MPAS are available, each car is "located" / identified in the Web Database, based on the following vehicle characteristics: **_model, capacity, max power, fuel, transmission type, wheel drive and carbody_** (carbody of vehicle 3 is different that what is found on the web database). Data are then updated with the **_given test mass as the new reference mass_**, and used as an input for the Parametric CO2MPAS runs.

The runs are performed for two different "scenarios":
1. The known engine speed and temperature are provided as an input to the model; that way the error of the tool on the calculation of the engine power and then fuel consumption is assessed
2. The engine speed and temperature are calculated by the model; the difference between these runs and those of "Scenario 1" provides an estimation of the error of the tool in the calculation of the engine speed and engine temperature and its effect on the fuel consumption and CO2 emissions.

**To do: 
1. Add a scenario 3 and 4 when only one of the speed and temperature is provided, mainly in order to assess the error of the temperature model!
2. Present and analyze results for each of the previous scenarios!**

#Results

Some first results of the Parametric CO2MPAS runs are presented bellow. 

The following results regard only **veh1** out of the four available, and only **one trip - and its repetitions**.

### Results for one repetition of one trip

![](https://github.com/stefanosts/reporting/blob/master/images/real_trips/engine_speed.PNG)
![](https://github.com/stefanosts/reporting/blob/master/images/real_trips/instantaneous_co2.PNG)
![](https://github.com/stefanosts/reporting/blob/master/images/real_trips/cummulative_co2.PNG)

### Summary results for all repetitions of one trip

![](https://github.com/stefanosts/reporting/blob/master/images/real_trips/summary.PNG)

## Discussion

To be filled.