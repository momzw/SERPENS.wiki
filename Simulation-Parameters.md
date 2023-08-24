Parameters are saved inside a textfile, namely the _resources/input_parameteres.txt_. 
You will find them saved as Python dictionaries.

This page will guide you through all the parameters, their meaning and recommended values.

## Integration Specifics
These parameters define how the simulation advances and what kind of circumstances we deal with. 
An entry to the file may look like this:
> {"integration_specifics": {"moon": true, "sim_advance": 0.01, "num_sim_advances": 60, "stop_at_steady_state": false, "gen_max": null, "r_max": 4, "random_walk": false, "radiation_pressure_shield": false}}

Let's dive into each one of these keys:
* **"moon"** (boolean):<br> 
This determines if the simulation has an outgassing moon. If this value is set to _false_, SERPENS interprets it as if there was an outgassing planet instead of a moon. 
* **"sim_advance"** (float):<br> 
This value is the **fraction of an orbit** at which particles get added to the simulation. In the above setting, `"sim_advance": 0.01`, particles will get added to the system every 100th of an orbit. 
At the same time this determines how often SERPENS is going to save the state of the system. Not only do we add particles at each advance, but we also save and append the simulation to _archive.bin_ and _hash_library.pickle_ files. 
If you want to save the state of the system very often, but not necessarily want to add many particles, we can reduce the number of particles added per advance (see further down below). 
* **"num_sim_advances"** (int):<br>


## Thermal Parameters

## Species