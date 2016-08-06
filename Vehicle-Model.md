## Inputs

| Name | Units | Source / Comments | Parameter |
| ---- | ----- | ----------------- | --------- |
| Road Loads | - | Parametric Calculated Input | road_loads |
| Velocity Profile | km/hr, sec | Input | velocities, times |
| Angle Slope | radians | Default Input | angle_slope |
| Cycle Type | - | Input | cycle_type |

## Outputs

- **Accelerations [m/sec2]** / accelerations
- **Motive Powers [kW]** / motive_powers

## Source Code

```
def calculate_accelerations(times, velocities):
    return derivative(times, velocities / 3.6, k=1, dx=1, order=3)

def calculate_aerodynamic_resistances(f2, velocities):
    return f2 * velocities**2

def calculate_rolling_resistance(f0, angle_slope):
    return f0 * cos(angle_slope)

def calculate_velocity_resistances(f1, velocities):
    return f1 * velocities

def calculate_climbing_force(vehicle_mass, angle_slope):
    return vehicle_mass * 9.81 * sin(angle_slope)

def select_default_n_dyno_axes(cycle_type):

    _dyno_axes = {
        'WLTP': 2,
        'NEDC': 1
    }

    return _dyno_axes.get(cycle_type.upper(), 2)

def select_inertial_factor(n_dyno_axes):
    return 1.5 * n_dyno_axes

def calculate_rotational_inertia_forces(
        vehicle_mass, inertial_factor, accelerations):
    return vehicle_mass * inertial_factor * accelerations / 100

def calculate_motive_forces(
        vehicle_mass, accelerations, climbing_force, aerodynamic_resistances,
        rolling_resistance, velocity_resistances, rotational_inertia_forces):

    # namespace shortcuts
    Frr = rolling_resistance
    Faero = aerodynamic_resistances
    Fclimb = climbing_force
    Fvel = velocity_resistances
    Finertia = rotational_inertia_forces

    return vehicle_mass * accelerations + Fclimb + Frr + Faero + Fvel + Finertia

def calculate_motive_powers(motive_forces, velocities):
    return motive_forces * velocities / 3600
```