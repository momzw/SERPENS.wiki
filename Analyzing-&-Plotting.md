After you run a SERPENS simulation using a `SerpensSimulation` instance, you need to create an instance of `SerpensAnalyzer` in order to view the results.<br>
By plotting particle- and density maps of an (exo-)planetary system at different timesteps, SERPENS allows you to visualize the particle environment.
This is the most direct way to get an idea about the timely evolution of the system and helps interpret results. 

# SERPENS Analyzer
In order to proceed with analyzing the results from your simulation, create an instance of the `SerpensAnalyzer`. It is the part of SERPENS, which is responsible for calculating densities using a Delaunay Field Density Estimator (DTFE).<br>
Arguments for the Analyzer are 
* **"save_output"** (boolean) (optional):<br>
States whether plots should be saved or not. If set to _True_, SERPENS will create an _output_ subfolder (if not already present), which will contain additional folders created upon plot generation.<br>
Default _False_. 
* **"folder_name"** (str) (optional):<br>
Name of the subfolder _output/**folder_name**/_ the plots will be saved in. If not provided, the folder will be named by a string containing the date and UTC time of execution.<br>
Default _None_ (use UTC as folder name). 
* **"save_archive"** (boolean) (optional):<br> 
States whether the currently present simulation archive should also be saved inside the output subfolders. This is important if you want to switch between different simulations or want to re-analyze the current simulation in a later point in time (your time, not the simulation time).<br>
Default _False_.
* **"reference_system"** (str) (optional):<br>
This may either be _heliocentric_ or _geocentric_. In a heliocentric system, the planet's motion will be captured in the plots. This means that the planet will be at different positions on the plot depending on your chosen timestep. If you specify the reference system to be geocentric, the planet will be at the same position in all timesteps.<br>
Default _"heliocentric"_.
* **"r_cutoff"** (float) (optional):<br>
If not 'None', all particles beyond a distance of _r_cutoff_ from the exoplanet (moon-source) or star (planet-source) will be removed from the plots. The unit of _r_cutoff_ is given in planetary radii (or stellar radii if no moon exists).<br>
Default _None_.
* **"z_cutoff"** (float) (optional):<br>
If not 'None', all particles with a distance of _z_cutoff_ to the (exo-)planet's orbital plane will be removed from the plots. The unit of _z_cutoff_ is given in planetary radii (or stellar radii if no moon exists).<br>
Default is _None_.
* **"v_cutoff"** (float) (optional):<br>
If not 'None', all particles with a velocity above the _v_cutoff_ threshold will be removed from the plots. The unit of _v_cutoff_ is m/s. 

## Top-Down Plots
One way to view the system is from a 90° angle to the orbital plane. This is achieved using the `top_down` function of the `SerpensAnalyzer`class.
```Python
sa = SerpensAnalyzer()
sa.top_down(timestep=45)
```
Valid **arguments** for this function are 
* **"timestep"** (int):<br>
The timestep of the simulation at which to plot.
* **"d"** (int) (optional):<br>
The dimensionality of density calculation. Passing _d=2_ results in top-down line-of-sight density calculations 1/cm^2, whereas _d=3_ yields standard particle densities 1/cm^3.<br>
Default is _3_. 
* **"scatter"** (boolean) (optional):<br>
States whether to plot a scatterplot. Keyword arguments may be passed to further specify the plot (see further below).<br>
Default is _True_.
* **"triplot"** (boolean) (optional):<br>
States whether to plot a Delaunay Triplot. Keyword arguments may be passed to further specify the plot (see further below).<br>
* **"show"** (boolean) (optional):<br>
States whether to show the plot.<br>
Note: If you want to save plots but not show them, you should set this argument to _False_ and `SerpensAnalyzer(save_output=True)`.

Valid **keyword arguments** are
* **"lvlmin"** (float):<br>
Minimum density to plot. Input is in log10: `lvlmin=-5`implies a minimum density of 10^-5 to be plotted.
* **"lvlmax"** (float):<br>
Maximal density to plot. Input is in log10: `lvlmax=5` implies a maximum density of 10^5 to be plotted.
* **"lim"** (float):<br> 
Boundary of the plot in units of planetary radii, centered on the planet (units of stellar radii, centered on the star if no moon exists). 
* **"celest_colors"** (list):<br>
Colors of the celestial objects. List items get passed to _matplotlib_. The list can have length less than the number of celestial objects. Any object beyond the length of the list will be colored in yellow.<br>
Default is _['yellow', 'sandybrown', 'yellow']_. 
* **"show_planet"** (boolean):<br>
States if the planet will be shown in the plot as a colored circle.<br>
Default is _True_.
* **"show_moon"** (boolean):<br>
States if the moon (if present) will be shown in the plot as a colored circle.<br>
Default is _True_.
* **"colormap"** (matplotlib.colormap):<br>
Colormap of scatterplots and colorbars. Color represents density.
* **"trialpha"** (float):<br>
Alpha-value (opacity) of the triplot. No effect if `triplot=False`.
