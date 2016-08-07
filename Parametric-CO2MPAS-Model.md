The present section provides a short description of the **_parametric CO2MPAS model_**, which can be found [here](https://github.com/stefanosts/co2mpas/tree/parametric).

The **_parametric CO2MPAS model_** is based on the **v1.1.1 version of CO2MPAS** (_commit:_ [113b09b](https://github.com/JRCSTU/co2mpas/commit/113b09b23d1865aec74676eaf68d510e3009e159)), while the main differences between the two models are described bellow.

In the purpose section the reasoning behind the development of this tool is given, while on the methodology section the tool is described highlighting the differences among the two models, the Parametric CO2MPAS model and the Official CO2MPAS model. Last, on the results section, the validation of the tool towards a pool of measured cars is presented. 

# Purpose

The main purpose of the present exercise is the development of a vehicle / fleet simulation tool which will be able to simulate, with a good accuracy, **fuel consumption and CO2 emissions from fleets**, both under **real life and test conditions**. The tool should be able to capture the effects of various scenarios - e.g. technology penetration scenarios, fleet composition scenarios, etc -, both qualitatively and quantitatively.

Parametric CO2MPAS builds on the [Official CO2MPAS Model](https://co2mpas.io/), which allows the back-translation of a WLTP test to the equivalent NEDC CO2 emission value. Several studies describe the Official CO2MPAS Model, a few are provided here:

- ...
- ...
- ...

The current exercise targets the expansion of the official tool's functionalities, mainly adding the capability of running simulations only with "parametric" - e.g. not arrays - input data, and thus by-passing the calibration steps. A detailed explanation of the previous, along with the definition of the additional inputs required to achieve that, is presented bellow. 

# Methodology

## Main Structure of the Tool

The following visual presents the main outline of the Parametric CO2MPAS structure.

<img src="https://github.com/stefanosts/reporting/blob/master/images/parametric/outline/outline.png" width="480">

The tool is structured on three different steps, as further described in the following three paragraphs.

### Step 1: Inputs

The **Inputs** part of the tool starts from the raw inputs provided from the user and goes towards the complete pool of input data used in the various Parametric CO2MPAS sub-models. A comprehensive analysis of the **Inputs** part can be found in the relative section bellow.

**The Inputs Model**
<img src="https://github.com/stefanosts/reporting/blob/master/images/parametric/outline/outline.png" width="480">

### Step 2: Drivetrain

The **Drivetrain** part of the Parametric CO2MPAS includes the various sub-models of the vehicle's drivetrain, **excluding the engine**. 

The calculation starts from the velocity profile, and respecting the energy / power equilibriums in the various steps goes **backwards** from the forces applied to the vehicle and the wheels, to the final drive, the gearbox, (the clutch / torque converter), up to the output of the engine.

**The Drivetrain Model**
<img src="https://github.com/stefanosts/reporting/blob/master/images/parametric/outline/outline_drivetrain.png" width="480">
  
### Step 3: Engine

**The Engine Model / The Perturbations Model**
<img src="https://github.com/stefanosts/reporting/blob/master/images/parametric/outline/outline_drivetrain.png" width="480">

### CO2MPAS Official 

As a reference, the main structure of the official CO2MPAS tool can be found [here](https://co2mpas.io/explanation.html), whereas it has to be noted that the Parametric CO2MPAS is focusing on the **prediction** parts, neglecting mainly the **calibration** and **inputs "combination"** steps.

## Input Data

Parametric CO2MPAS main inputs are provided in the table bellow.

| Name | Units | Values / Comments | 
| ---- | ----- | ----------------- | 
| Aspiration Method | - | Turbo or Natural Aspiration / Turbo concerns all charging technologies | 
| Dynamic Rolling Radius | mm | | 
| Engine Capacity | cc | | 
| Final Drive Ratio | - | | 
| Fuel | - | | 
| Gear Box Ratios | - | | 
| Gear Box Type | - | manual or automatic | 
| Mass in Running Order | kg | | 
| Nominal Power | kW | | 
| Nominal Speed | RPM | |
| Nominal Torque | Nm | | 
| Reference Mass | kg | | 
| Start Stop Technology | - | | 
| Stroke | mm | | 
| Unladen Mass | kg | | 
| Velocity Profile | km/hr, sec, - | Velocity, Time, Gears | 
| Wheel Drive | - | 2WD or 4WD | 
 
A full list including all input data required is provided [here](https://github.com/stefanosts/reporting/wiki/Parametric-CO2MPAS-Inputs), while the calculation of the unknown parameters and some discussion is provided [here](https://github.com/stefanosts/reporting/wiki/Parametric-CO2MPAS-Inputs-Calculation). 

### Road Loads

The description of the work performed for the definition of the Road Loads is available in the [Road Loads](https://github.com/stefanosts/reporting/wiki/Road-Loads) section.

## Sub-Models

The main two models of the CO2MPAS tool concern the fuel consumption / co2 emissions calculation and the temperature calculation. The basics of the two models, along with a list of the additional models, can be found bellow.

### Fuel Consumption Model

The Fuel Consumption Model of the Parametric CO2MPAS is based on the **Extended Willans Lines Model** and is physically represented as follows:

![](https://github.com/stefanosts/reporting/blob/master/images/parametric/fuel_cons/fc1.PNG)

, where:

![](https://github.com/stefanosts/reporting/blob/master/images/parametric/fuel_cons/fc2.PNG)
![](https://github.com/stefanosts/reporting/blob/master/images/parametric/fuel_cons/fc3.PNG)
![](https://github.com/stefanosts/reporting/blob/master/images/parametric/fuel_cons/fc4.PNG)

A more detailed description is available [here](https://github.com/stefanosts/reporting/wiki/Parametric-CO2MPAS-Fuel-Consumption-Model).

### Thermal Model

The temperature calculation of the Parametric CO2MPAS model is based on the energy equilibrium between the heat produced by the combustion of fuel and the various thermal losses, e.g. exhaust gases, temperature increase of engine body, cooling, etc.

The main function is separated on the cold and hot phases of the cycle and it is physically expressed as:

**Cold Phase**

![](https://github.com/stefanosts/reporting/blob/master/images/parametric/thermal/thermal1.PNG) 

**Hot Phase**

![](https://github.com/stefanosts/reporting/blob/master/images/parametric/thermal/thermal2.PNG)

, where

![](https://github.com/stefanosts/reporting/blob/master/images/parametric/thermal/thermal3.PNG)  

and the different constants are provided either as an input to the model or calculated by empirical functions.

A more detailed description of the temperature calculation model used in the Parametric CO2MPAS, is available [here](https://github.com/stefanosts/reporting/wiki/Parametric-CO2MPAS-Thermal-Model).

### Additional Models

- [Engine Speed Model](https://github.com/stefanosts/reporting/wiki/Engine-Speed-Model)
- [Engine Power Model](https://github.com/stefanosts/reporting/wiki/Engine-Power-Model)
- [Gearbox Model](https://github.com/stefanosts/reporting/wiki/Gearbox-Model)
- [Start / Stop Model](https://github.com/stefanosts/reporting/wiki/Start-Stop-Model)
- [Cold Start Model](https://github.com/stefanosts/reporting/wiki/Cold-Start-Model)
- [Electrics Model](https://github.com/stefanosts/reporting/wiki/Electrics-Model)
- [Final Drive Model](https://github.com/stefanosts/reporting/wiki/Final-Drive-Model)
- [Vehicle Model](https://github.com/stefanosts/reporting/wiki/Vehicle-Model)
- [Wheels Model](https://github.com/stefanosts/reporting/wiki/Wheels-Model)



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

A first approach towards validating Parametric CO2MPAS on real world emissions is described in the section [Parametric Validation Real Trips](https://github.com/stefanosts/reporting/wiki/Parametric-Validation---Real-Trips), while the ipython / gist with the detailed description of the work is provided [here]() (_Link not available, confidential data!_).

## Summary
