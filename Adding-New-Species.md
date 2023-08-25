It is likely that you will want to simulate a variety of species, many of which might be new to SERPENS.<br>
However, in order to do so you need to edit the source code. I will guide you through the necessary steps on this page. 

1. Edit **species.py**:<br>
The dictionary class variable _species_info_ contains information about the **mass-number** of the species and includes an associated **id**.
Latter requires only adding 1 to the previous entry.<br>
Let's add iron (Fe) to SERPENS!
```
class Species(SpeciesSpecifics):

    species_info = {
        "Na": (23, 1),
        "S": (32, 2),
        "O": (16, 3),
        "O2": (32, 4),
        "H": (1, 5),
        "H2": (2, 6),
        "NaCl": (58.44, 7),
        "SO2": (64, 8),
        "O+": (16, 9),
        "CO2": (44, 10),
        "K": (39, 11),
        "Fe": (55.845, 12)
    }
  
    # ... rest of the code.
```
Iron has an atomic mass of 55.845u. As you can see, we only had to enter the chemical symbol, atomic mass and increase the previous id by one. 