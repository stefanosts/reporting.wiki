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

# Results