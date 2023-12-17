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

| Key                  | Type  | Description                                                                                                                                      | Example                                                                                |
|----------------------|-------|--------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| `sim_advance`        | float | This value is the **fraction of an orbit** at which particles get added to the simulation.                                                       | `"sim_advance": 0.01`, particles will get added to the system every 100th of an orbit. |
| `"num_sim_advances"` | int   | Default number of advances the simulation will run in the `SerpensScheduler`. Necessary argument for the `SerpensSimulation` `advance` function. | `"num_sim_advances": 60`, 60 simulation advances.                                      |


Let's dive into each one of these keys:
* `sim_advance`(float):<br> 
This value is the **fraction of an orbit** at which particles get added to the simulation. In the above setting, `"sim_advance": 0.01`, particles will get added to the system every 100th of an orbit. 
At the same time this determines how often SERPENS is going to save the state of the system. Not only do we add particles at each advance, but we also have the option to save and append the simulation to _archive.bin_ and _hash_library.pickle_ files (depends on the `save_freq` parameter). 
If you want to save the state of the system very often, but not necessarily want to add many particles, we can reduce the number of particles added per advance (see further down below). 
* **"num_sim_advances"** (int):<br>
This is the number of advances the simulation will undertake if run through the _SerpensScheduler_ or _interface.py_ script. Otherwise this is the **necessary argument for the SerpensSimulation "advance" function**. In the above case, `"num_sim_advances": 200`, the simulation will advance 200 times. That means that it will add particles 200 times and potentially save it 200 times (depends on the `save_freq` parameter). If the value for _sim_advance_ is set to 0.01, a value of 200 for _num_sim_advances_ means that the simulation will propagate the system for two orbits of the sourcing object (moon or planet). 
* **"stop_at_steady_state"** (bool):<br>
If this is set to _true_, the simulation will check the change in number of particles in the simulation. If the number of particles does not change by more than 50 in 10 consecutive advances, SERPENS will abort the simulation after one more orbit revolution. 
* **"gen_max"** (int):<br>
After _gen_max_ number of advances, SERPENS will stop inserting new particles into the system but continue to track those that remain in orbit. 
This is generally set to _null_ or _None_. 
* **"r_max"** (int):<br>
This value is in units of planetary radii (if _moon_ is _true_) or stellar radii (if _moon_ is _false_). Particles beyond this radial distance get removed from the simulation. 
* **"random_walk"** (boolean):<br>
Please leave this value at _false_. It is WIP and aims to allow the user to simulate non-reactive collisions in form of a random-walk. 
* **"radiation_pressure_shield"** (boolean):<br>
In case of strong radiation pressure, it may be interesting to turn off radiative forces while particles remain hidden behind the planet. In order for this to have an effect, the involved species need to have their _beta_ parameter set. 

## Thermal Parameters
These parameters define the behaviour of thermally evaporated particles.<br>
An entry to the file may look like this:
> {"thermal_evap_parameters": {"source_temp_max": 2703, "source_temp_min": 1609, "spherical_symm_ejection": true}}
* **"source_temp_max"** (float):<br>
This value is the maximum temperature of the outgassing source (generally surface-temperature). 
* **"source_temp_min"** (float):<br>
This value is the minimum temperature of the outgassing source (generally surface-temperature). 
* **"spherical_symm_ejection"** (boolean):<br>
If this value is set to _false_, a latitude- and longitude dependent model will be applied to interpolate between maximum and minimum temperature. 
Otherwise ejection will be independent of location on the source and the evaporation temperature will be set as the mean between maximum and minimum. 

## Species Parameters
These parameters define what species are present in the simulation and what their properties are.
I suggest to work with only a single species, but SERPENS allows for the presence of multiple species at once.<br> 
An entry to the file may look like this:
> {"species1": {"name": "Na", "n_th": 0, "n_sp": 500, "mass_per_sec": 63095, "model_smyth_v_b": 950, "model_smyth_v_M": 15240, "lifetime": 240, "beta": 3.19, "shielded_lifetime": 10800}}<br>
> {"species2": {"name": SO2, ...}}<br>
> ...
* **"name"** (str):<br>
Once a species has been defined and implemented, we can access it by its chemical symbol. You can also add species with the same name, but different in at least one other parameter. 
* **"n_th"** (int):<br>
The number of particles that are generated through thermal evaporation at each advance.
* **"n_sp"** (int):<br>
The number of particles that are generated through sputtering at each advance. 
* **"mass_per_sec"** (float):<br:
Physical mass-loss rate of the sourcing planet/moon for this species. This value acts as a weight-factor for the simulation (super-)particles and is important for accurate density estimates. 
* **"model_smyth_v_b"** (float):<br>
Important **sputtering** velocity probability distribution parameter in units of m/s. It is a measure for the most-likely velocity a sputtered particle has. 
* **"model_smyth_v_M"** (float):<br>
Important **sputtering** velocity probability distribution parameter in units of m/s. It is a measure for the maximum achievable velocity during sputtering. 
* **"lifetime"** (float):<br>
The lifetime of the species in orbit in seconds. May also be thought of as the inverse reaction rate.
* **"beta"** (float):<br>
Radiation pressure beta defined as beta = Frad/Fgrav. A value >1 means radiative forces are more imporant than gravity. Significant for (Ultra-) Hot Jupiter systems. 
* **"shielded_lifetime"** (float):<br>
If _radiation_pressure_shield_ has been set to _true_ in the integration specifics, particles inside the shadow of the planet will have their lifetime increased to this value (in seconds). 