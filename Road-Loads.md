The present section describes the work performed in order to define a standard process for the calculation of a vehicle's Road Loads to be used for the Parametric CO2MPAS simulations.

# Purpose

A standard issue when trying to simulate a vehicle is the lack of available information concerning the definition of its road loads. The present work describes the various assumptions for the definition of a standardized process allowing the definition of both NEDC and WLPT road loads, starting from standard / easy to access characteristics of a vehicle.

In order to achieve the previous various sources have been used:
- _Addendum 82: Regulation No. 83, UNECE_
- _The BOSCH Guide_
- The draft document _"RL_transformation_formulas.doc"_
- Various spreadsheets developed and used along the _WLTP/NEDC Correlation Exercise_ (e.g. AF's spreadsheet for the Calculation of Road Load Coefficients for WLTP derived from NEDC Road Loads).

# Methodology

## Definition of Masses

**To be cross-checked with the script for the preparation of the web database**

A list of the required vehicle masses for the calculation of the Road Loads is provided bellow:

- **Mass in Running Order** (MRO) is defined as in Article 2(4)(a) of Commission Regulation (EU) No 1230/2012.
- **Reference Mass** (RM) is defined as `RM = MRO - 75 + 100` [kg]
- **Max Permissible Mass** (MM), when not available is defined as `MM = RM + 500` [kg]

## Definition of Aerodynamic Drag

### Frontal Area

The Frontal Area (FA) of the vehicle is defined as `FA = W * H * 0.84`, where W represents the width [m] and H the height [m] of the vehicle. The factor 0.84 is an empirical factor used for the correction of the "dead" areas of the product of width and height, e.g. area between ground and vehicle's bottom side in-between the wheels, side areas between vehicle's sides and tips of mirrors, etc. More information on the definition of this factor can be found [here]() (**TO BE DEFINED**, @Ankostis script on this definition, where is that?).
 

# Results
