Parameters are saved inside a textfile, namely the _resources/input_parameteres.txt_. 
You will find them saved as Python dictionaries.

This page will guide you through all the parameters, their meaning and recommended values.

## Integration Specifics
These parameters define how the simulation advances and what kind of circumstances we deal with.<br>
An entry to the file may look like this:
> {"integration_specifics": {"moon": true, "sim_advance": 0.01, "num_sim_advances": 200, "stop_at_steady_state": false, "gen_max": null, "r_max": 4, "random_walk": false, "radiation_pressure_shield": false}}

Let's dive into each one of these keys:
* **"moon"** (boolean):<br> 
This determines if the simulation has an outgassing moon. If this value is set to _false_, SERPENS interprets it as if there was an outgassing planet instead of a moon. 
* **"sim_advance"** (float):<br> 
This value is the **fraction of an orbit** at which particles get added to the simulation. In the above setting, `"sim_advance": 0.01`, particles will get added to the system every 100th of an orbit. 
At the same time this determines how often SERPENS is going to save the state of the system. Not only do we add particles at each advance, but we also have the option to save and append the simulation to _archive.bin_ and _hash_library.pickle_ files (depends on the `save_freq` parameter). 
If you want to save the state of the system very often, but not necessarily want to add many particles, we can reduce the number of particles added per advance (see further down below). 
* **"num_sim_advances"** (int):<br>
This is the number of advances the simulation will undertake. In the above case, `"num_sim_advances": 200`, the simulation will advance 200 times. That means that it will add particles 200 times and potentially save it 200 times (depends on the `save_freq` parameter). If the value for _sim_advance_ is set to 0.01, a value of 200 for _num_sim_advances_ means that the simulation will propagate the system for two orbits of the sourcing object (moon or planet). 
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

## Species