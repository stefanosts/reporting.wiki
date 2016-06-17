# The Green Driving Tool

Short description of the tool / To be filled.

# Purpose

To be filled.

# Methodology

Description of the overall methodology: preparation of the database, meta-model, electrics, server.

## Use of CO2MPAS

Description of the work performed to prepare the database, using calibrated models representing the different segments. Segmentation, simulation plan, etc. To be filled.

## Use of the Web Database

The available data on the web database were used, along with the [Parametric CO2MPAS](https://github.com/stefanosts/reporting/wiki/Parametric-CO2MPAS-model), to prepare an alternative input database for the calibration of the Kriging meta-model. This targets at addressing the "perceived" limitations of using a unique pre-calibrated model of the [CO2MPAS tool](https://co2mpas.io/) as representative of a fleet segment, by using directly the inputs of real cars from the various segments. Additionally, this way the number of the calibrated Kriging meta-models could be limited to a restricted number of pre-defined segments - e.g. manuals or automatics, engine type and fuel - and thus improve both the hurdles of dealing with multiple databases for each segment and different engine types, and the calculation times of the tool.

In order to achieve that, the following two tasks had to be implemented on top of what had already been done for the [Web Database Runs](https://github.com/stefanosts/reporting/wiki/Web-Database-Runs).

1. Add two variables representing the **_slope_** and the **_auxiliaries power losses_** (representing Air Condition On/Off) to the inputs, and assign random numbers to them within the respective limits; Commit: [c3226be](https://github.com/stefanosts/co2mpas/commit/c3226be1d216dcd6686664bce64089bb8fbae102).

2. Add the complete set of outputs required for the calculation of the electrics / electrified vehicles, for each mini-phase; Commit: [a2a9614](https://github.com/stefanosts/co2mpas/commit/a2a96146f11b1065e0d74d66a6126391d37ac592).

The results of the above work / the [Parametric CO2MPAS](https://github.com/stefanosts/reporting/wiki/Parametric-CO2MPAS-model) runs for conventional vehicles, can be found [here](https://github.com/stefanosts/reporting/blob/master/data/green_driving/_results_conventionals.xlsx) (_results contained here concern the 1,292 cars of the final web database for 2015, and for the various WLTP mini-phases; the last rows represent the whole WLTP cycle for cross checking (as it can be seen from the initial T)_), while all results of the calibration of the Kriging meta-model on those are available here: _J:\Sustainable Transport Unit\CO2_from_Road_Transport\ComplemetaryActivities\GreenDriving\simulations\mm_3_.

For reference, the following pictures present the results of the Kriging meta-model for gasoline turbo vehicles.
  
![](https://github.com/stefanosts/reporting/blob/master/images/GT_AT_co2_emission.PNG)
![](https://github.com/stefanosts/reporting/blob/master/images/GT_AT_co2_hev.PNG)
![](https://github.com/stefanosts/reporting/blob/master/images/GT_AT_co2_phev.PNG)

As it can be seen, a first attempt was also made to calibrate meta-models both for conventional (_co2_emission_) and electric / electrified vehicles (_co2_hev & co2_phev_) in order to avoid running _"Claudio's model for electric vehicles"_ on the server side and use directly a meta-model for both types of vehicles. As it can be seen, the Kriging meta-model fails to capture well the results for the electric / electrified vehicles, leading to an alternative approach, as explained below. 

### Calibration of the Kriging meta-model for electrics

The Kriging approach is really sensitive to "non-continuous" outputs, where "steps" are present (_Put reference here_). As it can be seen from the raw data that is the case for the CO2 emissions from electric / electrified vehicles. This is expected given that the operation of electrics / electrified vehicles is highly affected by the various strategies included, which changes the way some of the outputs are calculated. In order to bypass this problem, all of possible outputs are calculated - as continuous variables - and fed into Kriging for calibration. The various strategies should be implemented at a later stage at the server side.

Results of _"Claudio's model for electric vehicles"_ - the input of Kriging - are provided [here](https://github.com/stefanosts/reporting/blob/master/data/green_driving/_results_electrics.xlsx). 

A script has been prepared to combine inputs and outputs per segment and produce the files to be used for the Kriging meta-model calibration (commit: [515a415](https://github.com/stefanosts/reporting/commit/515a415882db7c6cba606909176370645595bf6a)). The script is available [here](https://github.com/stefanosts/reporting/blob/master/activities/green_driving/reformat_to_kriging.py), while the results of the script's run / inputs for Kriging meta-model's calibration are available [here](https://github.com/stefanosts/datasets/tree/master/green_driving/mm/inputs) (_private repo_).

# Results

Move here / describe results.