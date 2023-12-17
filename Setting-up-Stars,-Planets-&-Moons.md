In SERPENS you are able to define your own (exo-)planetary system with custom celestial/gravitationally acting bodies by setting their basic physical properties and orbital parameters.

## The '_register_system_' Function

SERPENS provides a function that allows one to save a new celestial system to file using a dictionary. 
Some systems are pre-defined in SERPENS and can be found inside the _resources/objects.txt_ file, including the Jovian system with its 4 Galilean moons. However, Saturn is currently not part of the "standard library" of SERPENS. Let's, therefore, add Saturn with its moons Titan and Enceladus to it using the _register_system_ function! <br>

First, we need to collect all the parameters in a dictionary for the system with an outgassing Enceladus,

```Python
new_celest = {
    "SYSTEM-NAME": "SATURN",
    "star": {"m": 1.988e30,
             "r": 696340000
             },
    "Saturn": {"m": 1.898e27,
               "a": 1.43353e12,
               "e": 0.0565,
               "inc": 0.02145,
               "r": 58232000,
               "primary": 'star',
               },
    "Titan": {"m": 1.345e23,
              "a": 1221830e3,
              "e": 0.0292,
              "inc": 0.0029,
              "r": 2574e3,
              "primary": 'planet',
              },
    "Enceladus": {"m": 1.08e20,
                  "a": 237948e3,
                  "e": 0.0047,
                  "r": 252e3,
                  "primary": 'planet',
                  "source": True
                  }
        }
```
and afterwards we can simply forward it to the function:
```Python
import register_objects

register_system(new_celest)
```
That's it! <br>
**Note** that we always need one object labeled as a sourcing object (and not more than one). Even if you are not interested in simulating a sourcing object, we need to have this label somewhere in there. In case you don't want an outgassing object, simply set the number of particles generated per advance to zero in the [setup of parameters](https://github.com/momzw/SERPENS/wiki/Simulation-Parameters).<br>
**Note** that if you set up a system with an already existing name, the existing system will be overwritten.

## Accessing Objects from File

All celestial systems get saved inside the _resources/objects.txt_ file. When you open the file, you can directly edit each system. This might be the preferred way if you want to change single parameters of already defined systems. 