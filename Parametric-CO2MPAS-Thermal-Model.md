The temperature calculation of the Parametric CO2MPAS model is based on the energy equilibrium between the heat produced by the combustion of fuel and the various thermal losses, e.g. exhaust gases, temperature increase of engine body, cooling, etc.

The main function is separated on the cold and hot phases of the cycle and it is physically expressed as:

- **Cold Phase**

![](https://github.com/stefanosts/reporting/blob/master/images/parametric/thermal/thermal1.PNG) 

- **Hot Phase**

![](https://github.com/stefanosts/reporting/blob/master/images/parametric/thermal/thermal2.PNG)

, where

![](https://github.com/stefanosts/reporting/blob/master/images/parametric/thermal/thermal3.PNG)  

***

Bellow, the main python function for the calculation of the temperature, `calculate_coolant_temperatures`, is provided.

```
def calculate_coolant_temperatures(
        temperature_max, temperature_threshold, initial_engine_temperature, temperature_increase_when_engine_off,
        engine_coolant_flow, engine_coolant_constant, heat_to_engine, engine_fuel_lower_heating_value,
        engine_coolant_heat_capacity, engine_coolant_equiv_mass, engine_heat_capacity, engine_mass,
        fuel_consumptions, engine_powers_out, engine_speeds_out):
    """
    Calculates engine coolant temperatures [oC].

    :param temperature_max:
        Maximum allowed engine coolant temperature [oC].
    :type temperature_max: float

    :param temperature_threshold:
        Engine coolant temperature threshold, when the cooling system is enabled [oC].
    :type temperature_threshold: float

    :param initial_engine_temperature:
        Initial engine coolant temperature, on time = 0sec [oC].
    :type initial_engine_temperature: float

    :param temperature_increase_when_engine_off:
        Temperature increase grade @ zero RPM [-].
    :type temperature_increase_when_engine_off: float

    :param engine_coolant_flow:
        Percentage of flowing coolant mass (per sec), as of the total coolant mass [-].
    :type engine_coolant_flow: float

    :param engine_coolant_constant:
        .
    :type engine_coolant_constant: float

    :param heat_to_gas:
        Percentage of total fuel consumption heat energy lost to exhaust gases [-].
    :type heat_to_gas: float

    :param engine_fuel_lower_heating_value:
        Lower heating value of fuel [kJ/kg].
    :type engine_fuel_lower_heating_value: float

    :param engine_coolant_heat_capacity:
        Engine coolant heat capacity [kJ/kg].
    :type engine_coolant_heat_capacity: float

    :param engine_coolant_equiv_mass:
        Engine coolant equivalent mass [kg].
    :type engine_coolant_equiv_mass: float

    :param engine_heat_capacity:
        Engine heat capacity [kJ/kg].
    :type engine_heat_capacity: float

    :param engine_mass:
        Engine mass [kg].
    :type engine_mass: float

    :param fuel_consumptions:
        The instantaneous fuel consumption vector [g/s].
    :type fuel_consumptions: np.array, float

    :param engine_powers_out:
        Engine power vector [kW].
    :type engine_powers_out: np.array, float

    :param engine_speeds_out:
        Engine speed vector [RPM].
    :type engine_speeds_out: np.array, float

    :return:
        Engine coolant temperature vector [oC].
    :rtype: np.array
    """

    tmax = temperature_max
    tthres = temperature_threshold
    t0 = initial_engine_temperature
    tgrad = temperature_increase_when_engine_off
    cflow = engine_coolant_flow
    ccnst = engine_coolant_constant
    ccp = engine_coolant_heat_capacity
    cm = engine_coolant_equiv_mass
    ecp = engine_heat_capacity
    em = engine_mass
    h2e = heat_to_engine
    flhv = engine_fuel_lower_heating_value
    fc = fuel_consumptions
    p = engine_powers_out
    n = engine_speeds_out

    def calculate_dQ(
            fc, p, t, t0, tthres, flhv, h2e, cmcp, cflow):
        if fc <= 0:
            dQ = 0
        else:
            fh = fc * flhv
            dQ = fh * h2e
            if t > tthres:
                dQ -= cmcp * ((t - t0) * cflow)
        return dQ

    t = []
    l = len(fc)

    cmcp = ccp*cm

    t_ii = t0
    for i in range(l):

        if (t_ii >= tmax) or ((t_ii > tthres) and (p[i] <= 0)):
            t_i = t_ii - ccnst * (t_ii - tthres) / (tmax - tthres)

        elif n[i] > 0:
            dQ = calculate_dQ(
                    fc[i - 1], p[i - 1], t_ii, t0, tthres, flhv, h2e, cmcp, cflow)
            t_i = t_ii + dQ / (em * ecp)

        else:
            t_i = t_ii + tgrad

        t_ii = t_i
        t.append(t_i)

    return np.array(t)
```