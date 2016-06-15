This section presents the **_extended-phases web database runs_**, along with the various activities performed and the main results, to estimate the **_WLTP/NEDC correlation factors_**.

# Purpose

The activities herein presented target the extraction of **_WLTP/NEDC correlation factors_** using the data and the simulation tools that are available within the JRC CO2MPAS team. The main purpose of this exercise is to provide comments on the **_Determining Equivalent Targets memo of 05 Feb. 2016_** prepared by ___, and more specifically on the table entitled _"NEDC-WLTP correlation factors for TTW CO2 emissions for all drivetrain technologies and segments assessed for both passenger cars and LCVs"_.

# Methodology

In order to reach the above target, two separate strategies / methodologies have been identified and pursued separately, in order to estimate _in-house_ correlation factors and then compare them with the ones reported. 

### Use of the Green Driving tools and data.
The main idea here was to use the data derived from the different simulations / segments used in the Green Driving tool and extract the required correlation factors. The key reasoning was to use the vast amount of data that was already available, including both conventional and electrics / electrified vehicles for the various segments. Although, two issues arose:

* Available data was representative of real word driving and not "standardized tests".

_Solution :_ Use the calibrated **_Kriging Metamodel_** and re-run the simulation plans for the different segments with "standardized inputs", e.g. slope and auxiliaries losses (Air Condition) set to zero, taking advantage of the much faster simulation times of the metamodel as compared to CO2MPAS.

* No data required for the simulation of the electrics / electrified vehicles was available for the NEDC.

_Solution :_ Re-run the simulation plan using CO2MPAS 

### Use of the Web Database and the [Parametric CO2MPAS Model](https://github.com/stefanosts/reporting/wiki/Parametric-CO2MPAS-Model). 

# Results