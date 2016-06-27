A summary / outline of other, additional or complementary, activities is presented bellow.

***

### Kriging Implementation on Python

The simulation part of the Kriging Metamodel - NOT the calibration of the model - used in the Green Driving tool is implemented in Python. The whole project is contained [here](https://github.com/stefanosts/reporting/tree/master/activities/Kriging), including the various inputs / outputs of the tool and the target values originating from the runs of the original tool in Matlab, while the main function which is included in the [krig.py](https://github.com/stefanosts/reporting/tree/master/activities/Kriging/krig.py) file is presented here.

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

The conjuction of the previous function with MySQL and PHP, for the scopes of the [Green Driving Tool](https://github.com/stefanosts/reporting/wiki/Green-Driving), is implemented in the commit [84f8f4e](https://github.com/stefanosts/reporting/commit/84f8f4e3130bb12c8578db9043da11250c1157c7), as described bellow. 

The input array is sent from PHP to Python via:
```
$k = array(0=>1500,1=>1000,2=>1,3=>1,4=>1,5=>1,6=>1,7=>0,8=>0,9=>1.15,10=>0.56,11=>23,12=>0.1,13=>40,14=>23,15=>0);
$kriging_input_values = array($k, $k, $k)

$kriging_input_values = escapeshellarg(json_encode($kriging_input_values));
$result = shell_exec('C:\Users\mainelo\Downloads\WinPython-64bit-3.5.1.3\python-3.5.1.amd64\python C:\Users\mainelo\Downloads\WinPython-64bit-3.5.1.3\test\krig.py "'.$kriging_input_values.'" 2>&1');
```

Then Python calls the MySQL database on the server side, where the Kriging parameters are stored, runs the `KrigingCo2mpas` function and _prints_/sents back the result. 
```
import pymysql
	
conn = pymysql.connect(host='localhost', database='testgr_dri', user='root', password='XXXXXXXXXX')
cur = conn.cursor()
	
sh = {'ysc': 1, 'ssc': 2, 'theta': 1, 'beta': 1, 'gamma': 1, 's': 15}
	
X = pd.DataFrame(x) # The x input must be multiple segments ONLY: TO TEST
res = []
for table in tables:
   ysc = run_query(table, 'ysc', sh['ysc'], cur)
   ssc = run_query(table, 'ssc', sh['ssc'], cur)
   theta = run_query(table, 'theta', sh['theta'], cur)
   beta = run_query(table, 'beta', sh['beta'], cur)
   gamma = run_query(table, 'gamma', sh['gamma'], cur)
   s = run_query(table, 's', sh['s'], cur)

   r = KrigingCo2mpas(X, ysc, ssc, theta, beta, gamma, s)
   res.append(r)
		
cur.close()
conn.close()

def run_query(table, p, i, cur):
   q = "SELECT * FROM %s_%s"%(table, p)
	  cur.execute(q)
	
 	 d = {}
 	 for row in cur:
   		 d[row[0]] = row[1:]
		
	  return pd.DataFrame.from_dict(d, orient='index').reset_index(drop=True).astype('float')
```

The raw code can be found [here](https://github.com/stefanosts/reporting/blob/master/activities/Kriging/testph.php)  (test php side) and [here](https://github.com/stefanosts/reporting/tree/master/activities/Kriging/krig.py) (python side / krig.py).

Overall, as compared with running the kriging calculation from PHP, an improvement of ~9x has been in the calculation time has been achieved. It can be further optimized.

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