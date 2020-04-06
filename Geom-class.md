## Creating a class object
# init
- **atoms**: should be an array, but also accepts list or tuple. String is considered a single atom, and turned to array
- **coords**: should be (Natoms,3) array, if 1D array it is reshaped
- **identifier**: can be array or string. Tuple and list are converted to array, int and float to string. If string it is converted to np.array(Natoms*[str])
- **coord_unit**: case insensitive, accepts "angstrom", "bohr", "au", "a.u.", default is Angstrom
- **charges_dict**: dictionary of {"method": array(Natoms)}. Default is empty

# reading xyz
geom.from_xyz and geom_io.read_xyz allow to read an xyz file. 
```
g = geom.from_xyz("file.xyz", identifier = "A")
```
# from coordfile
geom.from_coordfile and geom_io.read_coords allow reading a coordinate file. The unit of the file can be specified (default Angstrom) and so should the desired unit for the geom object (default angstrom).
```
g = geom.from_coordfile("file.txt", identifier = "A", inp = "Angstrom", out = "Angstrom")
```
# from string
Strings can be used as well (e.g. printed by other modules).
```
g = geom.from_string(string, identifier = "A", inp = "Angstrom", out = "Angstrom")
```
# from .zr file
geom_io.read_zr returns two geometry objects

## Comparing
Several functions are available for comparisons of geom objects:
- __check_same_atoms__, __check_same_units__ will raise errors if the atoms or units, respectively, are not the same
- __have_same_atoms__, __have_same_units__ will return a boolean. It also allows for comparison to non-geom objects (e.g. strings) and returns False in case. 

- **==* and **!=** allow for comparison of type, unit, atoms, coords. the default threshold for coords is 1e-6, but can be changed.
```
 g.__eq__(g2,thresh=1e-05)
```
