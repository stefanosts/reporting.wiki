The present section provides the main functions for the calculation of the unknown parameters for running Parametric CO2MPAS, as they are defined in the section [Parametric CO2MPAS Inputs](https://github.com/stefanosts/reporting/wiki/Parametric-CO2MPAS-Inputs).

## Engine Parameters

Engine parameters are calculated based on the engine type from the empirical function bellow.

**@GEORGE WE NEED TO DEVELOP THAT. PLEASE PROVIDE SOME INFO TO ADD.**

```
def get_co2_params_new(max_power, capacity, eng_type):
    
    params = {
        'gasoline turbo': {
                'a': 0.8882*max_power/capacity+0.377,
                'b': -0.17988*(0.882*max_power/capacity+0.377)+0.0899,
                'c': -0.06492*(-0.17988*(0.882*max_power/capacity+0.377)+0.0899)+0.000117,
                'a2': -0.00266,
                'b2': 0,
                'l': -2.49882,
                'l2': -0.0025,
                't':2.7,
                'trg': 85.,
                },
        'gasoline natural aspiration': {
                'a': 0.8882*max_power/capacity+0.377,
                'b': -0.17988*(0.882*max_power/capacity+0.377)+0.0899,
                'c': -0.06492*(-0.17988*(0.882*max_power/capacity+0.377)+0.0899)+0.000117,
                'a2': -0.00385,
                'b2': 0,
                'l': -2.14063,
                'l2': -0.00286,
                't': 2.7,
                'trg': 85.,
                },
        'diesel': {
                'a': -0.0005*max_power+0.438451,
                'b': -0.26503*(-0.0005*max_power+0.43845)+0.12675,
                'c': -0.08528*(-0.26503*(-0.0005*max_power+0.43845)+0.12675)+0.0003,
                'a2': -0.0012,
                'b2': 0,
                'l': -1.55291,
                'l2': -0.0076,
                't': 2.7,
                'trg': 85.,
                }
        }
    
    return params[eng_type]
```

## Alternator Charging Currents

Alternator charging currents are calculated based on the alternator characteristics as follows:
```
acc1 = - alternator_nominal_power * 1000 * alternator_efficiency / alternator_nominal_voltage
acc2 = acc1 * 0.2
acc3 = 0.0

alternator_charging_currents = (acc1, acc2, acc3)
``` 

## Fuel Lower Heating Value

Fuel's lower heating value is provided from the dictionary bellow:
```
fhv = {'gasoline'   : 43000,
       'diesel'     : 43600,
       'LPG'        : 46000,
       'gas'        : 46000,
       'bioethanol' : 38000
      }
```

## Fuel Carbon Content

Fuel's carbon content is provided from the dictionary bellow:
```
fcc = {'gasoline'   : 3.153,
       'diesel'     : 3.153,
       'LPG'        : 3.014,
       'gas'        : 3.014,
       'bioethanol' : 2.820
      }
```

## Speed Velocity Ratios

Speed velocity ratios are calculated, for each gear, from the following function:
```
stv = 1000*fd*gbr/(60*2*3.14*rd)

, where:
- fd: final drive ratio
- gbr: gear box ratio for the specific gear
- rd: dynamic rolling radius
```

## Maximum Engine Speed

Maximum engine speed is calculated as a function of nominal engine speed, based on a linear regression performed on the measured cars data.

## Engine Capacity Functions

All data which are a function of the engine capacity are calculated on the basis of a linear regression on the measured cars data.

## Road Loads

Details on the calculation of the road loads are provided in the section [Road Loads](https://github.com/stefanosts/reporting/wiki/Road-Loads).

## AT Models

To be filled.