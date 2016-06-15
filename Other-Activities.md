A summary / outline of other, additional or complementary, activities is presented bellow.

***

### Kriging Implementation on Python

The simulation part of the Kriging Metamodel - NOT the calibration of the model - used in the Green Driving tool is implemented in Python. The whole project is contained [here](https://github.com/stefanosts/reporting/blob/master/Kriging), including the various inputs / outputs of the tool and the target values originating from the runs of the original tool in Matlab, while the main function which is included in the [krig.py](https://github.com/stefanosts/reporting/blob/master/Kriging/krig.py) file is presented here.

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