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
- **Unladen Mass Min** (UMMin) is defined as `UMMin = RM - 100` [kg]
- **Unladen Mass Max** (UMMax) is defined as `UMMax = UMMin + DUM` [kg], where `DUM = 0.00009 * UMMin^2 - 0.0364 * UMMin` [kg]  **- @GEORGE????????? -**
- **Laden Mass Max** (LM) is defined as equal to MM, `LM = MM` [kg]
- **Test Mass High** (TMH) is calculated as `TMH = UMMax + 100 + 0.15 * (LM - UMMax - 100)` [kg], _source: AF's spreadsheet_
- **Test Mass Low** (TML) is calculated as `TML = UMMim + 100 + 0.15 * (LM - UMMax - 100)` [kg], _source: AF's spreadsheet_.

## Definition of Aerodynamic Drag

The **Aerodynamic Drag** (Drag) is defined as `Drag = FA * Cw`, where FA and Cw are defined as presented in the following paragraphs.

The **Delta Drag** (DCDA) which captures the effect in the drag of the difference between the "best case" and the "worst case" cars within the same "category", is defined as `DCDA = 2 * 0.04`, _source: AF's spreadsheet_.

### Frontal Area

The Frontal Area (FA) of the vehicle is defined as `FA = W * H * 0.84`, where W represents the width [m] and H the height [m] of the vehicle. The factor 0.84 is an empirical factor used for the correction of the "dead" areas of the product of width and height, e.g. area between ground and vehicle's bottom side in-between the wheels, side areas between vehicle's sides and tips of mirrors, etc. This factor is provided [here](http://ecomodder.com/wiki/index.php/Vehicle_Coefficient_of_Drag_List), while it is validated also by an in-house exercise as it can be demonstrated [here]() (**TO BE DEFINED**, @Ankostis script on this definition, where is that?).

### Aerodynamic Coefficient

The Aerodynamic Coefficient (Cw) of the vehicle is provided by the following dictionary, based on the vehicles carbody type.

These values are taken from the **BOSCH Guide XXX** and ammended in order to capture the effect of advanced aerodynamic design of modern cars - when it was judged that the minimum value does not well define modern cars another value has been picked from the defined range.

```
def Cw(c):
   cw = {'cabriolet'     : 0.28,
         'sedan'         : 0.27,
         'hatchback'     : 0.3,
         'stationwagon'  : 0.28,
         'suv/crossover' : 0.35,
         'mpv'           : 0.3,
         'coupe'         : 0.27,
         'pick-up'       : 0.4,
         }
   return cw[c]
```
 
## Definition of Wheel Rolling Resistance

[B Regulation (EC) No 1222/2009 of the European Parliament and of the Council](http://www.etrma.org/uploads/Modules/Documentsmanager/20120530-reg-2009-1222-consolidated.pdf) defines the energy classes of the various tyres based on their rolling resistances:

![](https://github.com/stefanosts/reporting/blob/master/images/road_loads/wheels_energy_classes.PNG)

For the purposes of the present exercise C1 tyres of Energy Efficiency Class A are considered representative and thus the Wheel Rolling Resistance (WRR) is defined as equal to `WRR = 0.0065` [-].

The **Delta Wheel Rolling Resistance** (DRR) which captures the effect of the different tyres / in the rolling resistance of the difference between the "best case" and the "worst case" cars within the same "category", is defined as `DRR = 0.0105 - 0.008`, _source: AF's spreadsheet_.

## Definition of "physical" F0, F1, & F2

The three functions bellow define the "physical" road loads which are later used for the calculation of the regulated road load coefficients.

- `F0 = RM * WRR * 9.81` [N]
- `F2 = 0.5 * 1.2 * Drag / 3.6^2` [N/(km/h)]
- `F1 = -71.735 * F2 + 2.7609` [N/(km/h)^2], this function is derived from the measured cars and the known road load coefficients.







# Results
