A summary / outline of other, additional or complementary, activities is presented bellow.

***

### Test Temperature Model Functions

A script has been prepared to test various temperature model functions. The target is to test both the "physical" temperature model used in the [Parametric CO2MPAS Model](https://github.com/stefanosts/reporting/wiki/Parametric-CO2MPAS-model) on the pool of cars that have been measured, and other models before implementing them in the official version of [CO2MPAS](https://co2mpas.io/).

The draft script is accessible [here](https://github.com/stefanosts/reporting/blob/master/activities/other/test_temperature_functions.py), while some preliminary results are given bellow.

**_Initial Implementation_**

The initial physical model is used, amended with a linear effect of the square of the temperature in the delta Q
(Red is the simulation, black is the target points (CO2MPAS output)). _Commit:_ [2490c2e](https://github.com/stefanosts/reporting/commit/2490c2ec9e4e0b1e892eaf709362ec70801e024e)

![](https://github.com/stefanosts/reporting/blob/master/images/other/initial_implementation.png)


**_PID Type of Function_**

A simplified PID controller is implemented as a function for the temperature's calculation
(Red is the simulation, black is the target points (measurement)).
_Commit:_ [02933b6](https://github.com/stefanosts/reporting/commit/02933b6f797b96864d388494cda7729e8ab974e7)

![](https://github.com/stefanosts/reporting/blob/master/images/other/pid_type.png)


***

### Kriging Implementation on Python

The simulation part of the Kriging Metamodel - NOT the calibration of the model - used in the Green Driving tool is implemented in Python. The whole project is contained [here](https://github.com/stefanosts/reporting/tree/master/activities/Kriging), including the various inputs / outputs of the tool and the target values originating from the runs of the original tool in Matlab, while the main function which is included in the [krig.py]https://github.com/stefanosts/reporting/tree/master/activities/Kriging/krig.py) file is presented here.

```
def KrigingCo2mpas(x, ysc, ssc, theta, beta, gamma, s):
    """
    x is an array/dataframe with the following parameters:
    'Capacity', 'Mass', 'Driving', 'Transmission', 'Traction', 'SS', 'BERS',
    'MechLoad', 'AR', 'RR', 'Slope', 'T', 'P_C', 'AvgV', 'InitT'
    
    # Check inKrig_MGT.csv file
    """
    x = (x - ssc.ix[:,0].values) / ssc.ix[:,1].values
    
    sLL = x*beta.ix[1:, 0].values
    scalLossL = sLL.sum(axis=1) + beta.ix[0, 0]
    
    xtiled = np.tile(x, len(s)).reshape((-1, len(x.columns)))
    stiled = np.tile(s, (len(x), 1))

    corrFunFict = (stiled - xtiled)**2
    corrFunFict *= - theta.ix[:,0].values
    corrFun = np.exp(corrFunFict.sum(axis=1))
    corrFun = corrFun.reshape(len(x), len(s))
    
    sLR = corrFun*gamma.ix[:,0].values
    scalLossR = sLR.sum(axis=1)
    
    scalLoss= scalLossR + scalLossL

    return ysc.ix[0,0] + ysc.ix[1,0]*scalLoss
```

***

To be filled.