To be filled.

***

## Use of the web database

The available data on the web database were used, along with the [Parametric CO2MPAS](https://github.com/stefanosts/reporting/wiki/Parametric-CO2MPAS-model), to prepare an alternative input database for the calibration of the Kriging meta-model. This targets at addressing the "perceived" limitations of using pre-calibrated models of the [CO2MPAS tool](https://co2mpas.io/) as representatives of a fleet segment, by using directly the inputs of real cars from the various segments. Additionally, this way the number of the calibrated Kriging meta-models could be limited to a restricted number of pre-defined segments - e.g. manuals or automatics, engine type and fuel - and thus improve both the hurdles of dealing with multiple databases for each segment and different engine types, and the calculation times of the tool.

In order to achieve that, the following two tasks had to be implemented on top of what had already been done for the [Web Database Runs](https://github.com/stefanosts/reporting/wiki/Web-Database-Runs).

1. Add two variables representing the **_slope_** and the **_auxiliaries power losses_** (representing Air Condition On/Off) to the inputs, and assign random numbers to them within the respective limits; Commit: [c3226be](https://github.com/stefanosts/co2mpas/commit/c3226be1d216dcd6686664bce64089bb8fbae102).

2. Add the complete set of outputs required for the calculation of the electrics / electrified vehicles, for each mini-phase; Commit: [a2a9614](https://github.com/stefanosts/co2mpas/commit/a2a96146f11b1065e0d74d66a6126391d37ac592).

 