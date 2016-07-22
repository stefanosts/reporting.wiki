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

The results of the above work / the [Parametric CO2MPAS](https://github.com/stefanosts/reporting/wiki/Parametric-CO2MPAS-model) runs for conventional vehicles, can be found [here](https://github.com/stefanosts/reporting/blob/master/data/green_driving/_results_conventionals.xlsx) (_results contained here concern the 1,292 cars of the final web database for 2015, and for the various WLTP mini-phases; the last rows represent the whole WLTP cycle for cross checking (as it can be seen from the initial T)_), while all results of the calibration of the Kriging meta-model on those are available here: _J:\Sustainable Transport Unit\CO2_from_Road_Transport\ComplemetaryActivities\GreenDriving\simulations\mm_6_.

For reference, the following picture present the CO2 emission results of the Kriging meta-model for gasoline turbo manual vehicles.
  
![](https://github.com/stefanosts/reporting/blob/master/images/green_driving/GT_MT_co2_emission.PNG)

**_Update_**

After having identified a limitation of the previous approach for cases outside the strict "calibration space" of the Kriging - more specifically on the Road Loads and on the combinations of mass/F0 and the noise in F2 introduced by the roofbox - , we decide to extend the space by sampling more cars from the web database and adding a slight noise in parameters that should not "affect" the vehicles.

More specifically, the following steps have been performed (Commit: [16840ff](https://github.com/stefanosts/co2mpas/commit/16840ff4acfc19015407d8d04b42dafbd1e4c78d):

1. Extend the sample with cars from 2014 on-wards; approx. 3,700 cars in total
2. Further extend the sample with cars having the min and max capacity, power and mass for each segment (dt_mt, dt_at, gna_mt, etc) from all the database (all years); we choose the 100 cars for each case and we add them to the previously selected sample; this leads to an overall sample of 5,700 cars in total certainly including extreme cases
3. Add a noise to the reference mass; sampled from a normal distribution with mean = 1 and stdev = 0.1 (this is multiplied with the reference value)
4. Add a random noise to the wheel rolling resistance; can go from 0.0065 to 0.013
5. Add a noise to the frontal area; sampled from a normal distribution with mean = 1 and stdev = 0.1 (this is multiplied with the reference value)
6. Add a random noise to f1; can go from 1*reference value to 2*reference value.
7. Define min and max limits for each segment and each parameter and ask Lorenzo to implement those on the users' selection; the user should not be able to select input values outside this predefined range; bellow the ranges of the selected db (those may change after the co2mpas runs, e.g. completely wrong results)

Ranges:

| | Capacity [cc] | Power [kW] | Mass [kg] |
| ------- | :-----: | :-----: | :-----: |
| Segment |	min / max |	min / max |	min / max |
| DT_MT |	799 /	4164 |	30 /	180 |	742.5 /	3105 |
| DT_AT |	799 /	5934 |	30 /	368 |	718 /	3553.5 |
| GNA_MT |	617 /	8277 |	22 /	493 |	498 /	2945.5 |
| GNA_AT |	796 /	6750 |	29 /	515 |	674 /	3455.5 |
| GT_MT |	599 /	3980 |	33 /	340 |	668.5 /	2379.5 |
| GT_AT |	599 /	7993 |	37 /	882 |	730.5 /	3360 |


### Calibration of the Kriging meta-model for electrics

A first attempt to calibrate meta-models both for conventional (_co2_emission_) and electric / electrified vehicles (_co2_hev & co2_phev_) was made in order to avoid running _"Claudio's model for electric vehicles"_ on the server side and use directly a meta-model for both types of vehicles. Though, the Kriging meta-model fails to capture well the results for the electric / electrified vehicles, leading to an alternative approach, as explained below. 

The Kriging approach is really sensitive to "non-continuous" outputs, where "steps" are present (_Put reference here_). As it can be seen from the raw data that is the case for the CO2 emissions from electric / electrified vehicles. This is expected given that the operation of electrics / electrified vehicles is highly affected by the various strategies included, which changes the way some of the outputs are calculated. In order to bypass this problem, all of possible outputs are calculated - as continuous variables - and fed into Kriging for calibration. The various strategies should be implemented at a later stage at the server side.

Results of _"Claudio's model for electric vehicles"_ - the input of Kriging - are provided [here](https://github.com/stefanosts/reporting/blob/master/data/green_driving/_results_electrics.xlsx). 

A script has been prepared to combine inputs and outputs per segment and produce the files to be used for the Kriging meta-model calibration (commit: [515a415](https://github.com/stefanosts/reporting/commit/515a415882db7c6cba606909176370645595bf6a)). The script is available [here](https://github.com/stefanosts/reporting/blob/master/activities/green_driving/reformat_to_kriging.py), while the results of the script's run / inputs for Kriging meta-model's calibration are available [here](https://github.com/stefanosts/datasets/tree/master/green_driving/mm/inputs) (_private repo_).

# Results

Move here / describe results.