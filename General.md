# Introduction
Welcome to the geomtools wiki!
This module has a relatively large range of functionalities. If what you need is not available consider:
1. implementing it and submitting a merge request
2. asking me to implement it
3. checking if other modules (e.g. chemcoord) have that functionality

# Module structure
The module has 2 classes so far: geom and plane.
Geom objects store the following:
- the atoms (array of strings)
- the cartesian coordinates (array of floats)
- the unit of the coordinates
- optionally:
  - an identifier. This can be used to keep track of features of specific atoms, and can later be interpreted by other modules (e.g. pyscf)
  - a dictionary of point atomic charges with different methods
  
 

