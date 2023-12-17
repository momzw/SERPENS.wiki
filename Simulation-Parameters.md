Parameters are saved inside a `.json` file, namely the `resources/input_parameteres.json`. 
You will find them saved as Python dictionaries.

This page will guide you through all the parameters, their meaning and recommended values.

## Integration Specifics
These parameters define how the simulation advances and what kind of circumstances we deal with.<br>
An entry to the file may look like this:
```JSON
 {
    "INTEGRATION_SPECIFICS": {
      "sim_advance": 0.01,
      "num_sim_advances": 60,
      "stop_at_steady_state": false,
      "gen_max": null, "r_max": 4,
      "random_walk": false,
      "radiation_pressure_shield": false,
      "fix_source_circular_orbit": true
    },
```

| Key                           | Type  | Description                                                                                                                                                                                                                                         | Example                                                                                |
|-------------------------------|-------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| `"sim_advance"`               | float | This value is the **fraction of an orbit** at which particles get added to the simulation.                                                                                                                                                          | `"sim_advance": 0.01`, particles will get added to the system every 100th of an orbit. |
| `"num_sim_advances"`          | int   | Default number of advances the simulation will run in the `SerpensScheduler`. Necessary argument for the `SerpensSimulation` `advance` function.                                                                                                    | `"num_sim_advances": 60`, 60 simulation advances.                                      |
| `"stop_at_steady_state"`      | bool  | If `True`, the simulation will check the change in number of particles in the simulation. If the number of particles does not change by more than 50 in 10 consecutive advances, SERPENS will abort the simulation after one more orbit revolution. |                                                                                        |
| `"gen_max"`                   | int   | After _gen_max_ number of advances, SERPENS will stop inserting new particles into the system but continue to track those that remain in orbit. This is generally set to _null_ or _None_.                                                          | `"gen_max": 30`, particles stop being added after advance 30.                          |
| `"r_max"`                     | int   | Particles beyond this radial distance from the source's primary get removed from the simulation. Units are in primary radii (typically planetary or stellar radii).                                                                                 | `"r_max": 20`, particles beyond 20 primary radii get removed from the simulation.      |
| `"radiation_pressure_shield"` | bool  | In case of strong radiation pressure, it may be interesting to turn off radiative forces while particles remain hidden behind the planet. In order for this to have an effect, the involved species need to have their _beta_ parameter set.        |                                                                                        |

> [!NOTE]  
> `"sim_advance"` also determines how often SERPENS saves the state of the system. Not only do we add particles at each advance, but we also have the option to save and append the simulation to _archive.bin_ and _hash_library.pickle_ files (depending on the `save_freq` parameter). If you want to save the state of the system very often, but not necessarily want to add many particles, we can reduce the number of particles added per advance (see further down below).

## Thermal Parameters
These parameters define the behaviour of thermally evaporated particles.<br>
An entry to the file may look like this:

```JSON
 {
    "THERMAL_EVAP_PARAMETERS": {
      "source_temp_max": 2703,
      "source_temp_min": 1609,
      "spherical_symm_ejection": true
    },
 }
```

| Key                          | Type  | Description                                                                                                                                                                                                                                                                          |
|------------------------------|-------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `"source_temp_max"`          | float | Maximum temperature of the outgassing source.                                                                                                                                                                                                                                        |
| `"source_temp_min"`          | float | Minimum temperature of the outgassing source.                                                                                                                                                                                                                                        |
| `"spherical_symm_ejection"`  | bool  | If `False`, a latitude- and longitude dependent model will be applied to interpolate between maximum and minimum temperature. Otherwise ejection will be independent of location on the source and the evaporation temperature will be set as the mean between maximum and minimum.  |



## Species Parameters
These parameters define what species are present in the simulation and what their properties are.
I suggest to work with only a single species, but SERPENS allows for the presence of multiple species at once.<br> 
An entry to the file may look like this:

```JSON
[
  {
    "species1": {
      "name": "Na",
      "n_th": 0,
      "n_sp": 200,
      "mass_per_sec": 63095,
      "sput_spec": {
        "model_smyth_v_b": 950,
        "model_smyth_v_M": 15240
      },
      "lifetime": 240,
      "beta": 3.19,
      "shielded_lifetime": 10800
    }
  },
  {
    "species2": {
      "name": "SO2",
      "n_th": 0,
      "n_sp": 400,
      "mass_per_sec": 10000,
      "sput_spec": {
        "model_smyth_v_b": 800,
        "model_smyth_v_M": 14000
      },
      "lifetime": 800,
      "beta": 2.0
    }
  }
]
```


| Key                   | Type  | Description                                                                                                                                                                                                                                  |
|-----------------------|-------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `"name"`              | str   | Chemical symbol of the species.                                                                                                                                                                                                              |
| `"n_th"`              | int   | Number of particles that are generated through thermal evaporation at each advance.                                                                                                                                                          |
| `"n_sp"`              | int   | Number of particles that are generated through sputtering at each advance.                                                                                                                                                                   |
| `"mass_per_sec"`      | float | Physical mass-loss rate of the sourcing planet/moon for this species. This value acts as a weight-factor for the simulation (super-)particles and is important for accurate density estimates.                                               |
| `"sput_spec"`         | dict  | Sputtering parameters. Most important parameters are **model_smyth_v_b** and **model_smyth_v_M** which are measures for the most-likely particle velocity and maximum achievable velocity through sputtering, respectively. Units are in SI. |
| `"lifetime"`          | float | Lifetime of the species in orbit in seconds. May also be thought of as the inverse reaction rate.                                                                                                                                            |
| `"beta"`              | float | Radiation pressure beta defined as beta = F_rad/F_grav. A value > 1 means radiative forces are more imporant than gravity. Significant for (Ultra-) Hot Jupiter systems.                                                                     |
| `"shielded_lifetime"` | float | If `"radiation_pressure_shield"` has been set to _True_ in the **integration specifics**, particles inside the shadow of the planet will have their lifetime increased to this value (in seconds).                                           |

> [!IMPORTANT]  
> Any chemical species has first to be implemented. Currently supported are: Na, H, H2, O, O2, NaCl, SO2, CO2, K.

> [!TIP]
> You can also add multiple species with the same chemical symbol, but different in at least one other parameter.