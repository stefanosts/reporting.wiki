This section presents the various activities performed and the main results, to estimate the **_WLTP/NEDC correlation factors_**.

# Purpose

The activities herein presented target the extraction of **_WLTP/NEDC correlation factors_** using the data and the simulation tools that are available within the JRC CO2MPAS team. The main purpose of this exercise is to provide comments on the **_Determining Equivalent Targets memo of 05 Feb. 2016_** prepared by ___, and more specifically on the table entitled _"NEDC-WLTP correlation factors for TTW CO2 emissions for all drivetrain technologies and segments assessed for both passenger cars and LCVs"_.

# Methodology

In order to reach the above target, two separate strategies / methodologies have been identified and pursued separately, in order to estimate _in-house_ correlation factors and then compare them with the ones reported. 

### Use of the Green Driving tools and data. [On-going/On-hold]
The main idea here was to use the data derived from the different simulations / segments used in the Green Driving tool and extract the required correlation factors. The key reasoning was to use the vast amount of data that was already available, including both conventional and electrics / electrified vehicles for the various segments. Although, two issues arose:

* Available data was representative of real word driving and not "standardized tests".

_Solution :_ Use the calibrated **_Kriging Metamodel_** and re-run the simulation plans for the different segments with "standardized inputs", e.g. slope and auxiliaries losses (Air Condition) set to zero, taking advantage of the much faster simulation times of the metamodel as compared to CO2MPAS. Under that scope the kriging model was implemented in python as described in the relative section [here](https://github.com/stefanosts/reporting/wiki/Other-Activities).

* No data required for the simulation of the electrics / electrified vehicles was available for the NEDC.

The existing simulation plan outputs from CO2MPAS included the required parameters, but the later were not among the selected data which were used for the MATLAB Kriging model calibration. 

_Solution :_ Towards that end, the data were reformated to include all the missing elements relative to the NEDC. Resulting data can be found [here](https://github.com/stefanosts/reporting/blob/master/data/for_ratios.zip) (`View Raw`).

* Data available for the simulation of the electrics / electrified vehicles on NEDC not adequate.

After having reformated and used the data of NEDC to calculate CO2 emissions for electric / electrified vehicles it was made clear that the model used for that purpose is highly sensitive on the duration of each mini-phase, with deteriorating results for longer sub-cycle durations. Indeed, since the respective model constitutes a simplification of _"Claudio's model for electric vehicles"_, built specifically for the needs of the Green Driving tool, it does not simulate the state of charge (SOC) evolution throughout the cycle, calculates the delta SOC based on the time percentage where power is positive / negative during the cycle, and thus is really sensitive on the cycle duration.

_Solution :_ Mini-phases were defined for NEDC - as demonstrated bellow - allowing for a division of the complete cycle to shorter parts where the error of the electrics / electrified vehicles model becomes negligible; as demonstrated for WLTP.

### Use of the Web Database and the [Parametric CO2MPAS Model](https://github.com/stefanosts/reporting/wiki/Parametric-CO2MPAS-Model). [On-going]

The ideas was to use the data available from the web database and extract the coefficients for the various segments. In order to 

**_extended-phases web database runs_**,

# Results