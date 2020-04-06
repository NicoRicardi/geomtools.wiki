# Introduction
Welcome to the geomtools wiki!
This module has a relatively large range of functionalities. If what you need is not available consider:
1. implementing it and submitting a merge request
2. asking me to implement it
3. checking if other modules (e.g. chemcoord) have that functionality

# Module structure
## Classes
The module has 2 classes so far: geom and plane.
### Geometry object
Geom objects store the following:
- **the atoms** (array of strings)
- **the cartesian coordinates** (array of floats)
- **the unit of the coordinates**
- optionally:
  - **an identifier.** This can be used to keep track of features of specific atoms, and can later be interpreted by other modules (e.g. pyscf)
  - a dictionary of** point atomic charges** with different methods
  
### Plane object
Plane object stores the following:
- **A,B,C,D**: parameters for the plane equation in the form Ax + By + Cz + D = 0

NB. Unit tracking and conversion is not implemented for planes yet.

## Submodules
The module is divided in:
- **geom.py** contains the geom and plane classes, their method functions and exception classes
- **geom_io.py"** contains all input-output functions 
- **transformations.py** contains all transformation-related functions (translation, rotation, etc...)
- **fragments.py** contains all fragment-related function (fragment combination, detection, etc...)

All method functions apply changes directly to the object, while standard function return a changed copy of the object.
e.g.

```
In [1]: g = geom("O", np.array([0.0, 0.0, 0.0]))
In [2]: g2 = transformations.transl(g, np.array([1.0, 2.0, 3.0])
In [3]: g
Out[3]: O    0.000000    0.000000    0.000000 
In [4]: g2
Out[4]: O    1.000000    2.000000    3.000000
In [5]: g.transl(np.array([1.0, 2.0, 3.0])
In [6]: g
Out[6]: O    1.000000    2.000000    3.000000

```



