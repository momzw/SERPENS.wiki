# Welcome to the SERPENS Wiki!
Here you will find documentation on all main functions of SERPENS and their arguments.<br>
I appreciate every kind of feedback and try to follow up on feature requests.<br>
You can contact me at moritz.meyerzuwestram@unibe.ch .

## Starting a SERPENS Simulation
SERPENS is a 3-D weighted Monte-Carlo particle simulation. Most of the work gets handled by the `SerpensSimulation` instance. After you have set up your [simulation parameters](https://github.com/momzw/SERPENS/wiki/Simulation-Parameters) (there are some default values set up when you download the repository) and defined the [gravitationally acting bodies](https://github.com/momzw/SERPENS/wiki/Setting-up-Stars,-Planets-&-Moons) (some are already implemented), you can start a simulation: 
```
from serpens_simulation import SerpensSimulation

number_of_simulation_advances = 50

ssim = SerpensSimulation(system="WASP-49")
ssim.advance(number_of_simulation_advances)
```
When run, the above will kick of a simulation of the WASP-49 exoplanet system as it has been set up in the [_resources/objects.txt_](https://github.com/momzw/SERPENS/wiki/Setting-up-Stars,-Planets-&-Moons) file with 50 advances. We distinguish between an _advance_ and a _timestep_: While an _advance_ is defined as a fraction of an orbit (the exact fraction can be set by the user) and responsible for the frequency of particle injection (at each advance particles get injected into the simulation), the _timestep_ is fixed and a parameter of the N-body numerical integration.<br>
There are only three relevant parameters for starting the simulation.<br>
A single one for the ´SerpensSimulation´:
* "**system**" (str):<br>
Name of the system to be analyzed. The name has to correspond to a system name inside the _resources/objects.txt_ file.<br>
And to for the ´advance´ method:
* "**num_sim_advances**" (int):<br>
Number of advances. Corresponds to the number of times particles get created in the simulation. The duration of a single advance can be set in the [parameters](https://github.com/momzw/SERPENS/wiki/Simulation-Parameters).
* "**save_freq**" (int):<br>
At each _save_freq_ advance, SERPENS will save the simulation state for later analysis. Can significantly improve runtime if many particles are present in the simulation. 


## Roadmap
* Improve installation routine using [Docker](https://www.docker.com/).
* Use the exoplanet.eu API to directly set up exoplanet systems by simply passing the name of the system. 
* Create a simulation-combiner to allow for multi-source simulations.
* ... 
