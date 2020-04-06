# Creating a class object
## \__init\__
- **atoms**: should be an array, but also accepts list or tuple. String is considered a single atom, and turned to array
- **coords**: should be (Natoms,3) array, if 1D array it is reshaped
- **identifier**: can be array or string. Tuple and list are converted to array, int and float to string. If string it is converted to np.array(Natoms*[str])
- **coord_unit**: case insensitive, accepts "angstrom", "bohr", "au", "a.u.", default is Angstrom
- **charges_dict**: dictionary of {"method": array(Natoms)}. Default is empty

## reading xyz
geom.from_xyz and geom_io.read_xyz allow to read an xyz file. 
```
g = geom.from_xyz("file.xyz", identifier = "A")
```
## from coordfile
geom.from_coordfile and geom_io.read_coords allow reading a coordinate file. The unit of the file can be specified (default Angstrom) and so should the desired unit for the geom object (default angstrom).
```
g = geom.from_coordfile("file.txt", identifier = "A", inp = "Angstrom", out = "Angstrom")
```
## from string
Strings can be used as well (e.g. printed by other modules).
```
g = geom.from_string(string, identifier = "A", inp = "Angstrom", out = "Angstrom")
```
## from .zr file
geom_io.read_zr returns two geometry objects

# Comparing
Several functions are available for comparisons of geom objects:
- __check_same_atoms__, __check_same_units__ will raise errors if the atoms or units, respectively, are not the same
- __have_same_atoms__, __have_same_units__ will return a boolean. It also allows for comparison to non-geom objects (e.g. strings) and returns False in case. 

- **==** and **!=** allow for comparison of type, unit, atoms, coords. the default threshold for coords is 1e-6, but can be changed.
```
 g.__eq__(g2,thresh=1e-05)
```
# Other operations
## Print and repr
The **\__str\__** and **\__repr\__** functions can be called explicitly or when the object is printed or called. Explicit calling allows to specify the desired number of decimal digits and the desired spacing.

**\__repr\__** always ignores g.identifier, **\__str\__** prints it by default but can also ignore it (set identifier=False).
```
 g.__str__(identifier=False, spacing=5, decimals=7)
```
## Unit conversion
The unit of a geom object can be changed. This avoid unit errors.
```
 g.change_coord_unit("au")
```
## Identifier
### strip, add, change
The functions strip_identifier, add identifier, change_identifier allow to set the identifier to empty string "", add an identifier, or change the identifier.
Identifier should be array or string, string is turned to __np.array(Natoms*[string])__. If list/tuple, it is turned to array. If int/float, it is converted to string.

### number in group
This functions allows to set the identifier to the number in group (e.g. C1,O1,H1,H2,C2,H3,H4,C3,...).

## Ghost atoms
Ghost atoms have basis functions but neither mass nor charge. Several programs and modules (Avogadro, pyscf,...) use the letter "X", so the same is done in geomtools.
###ghostify
__g.ghostify()__  and __ghostify(g)__ turn all atoms to their ghost analogous ("O"==> "XO", "C" ==> "XC")

## Charges
The keys of the charge dictionary are arbitrary. They can refer to methods to obtain the density, or methods to obtain the charges, or a combination. (e.g. HF,MP2,PBE or Mulliken,ChelPG or HF_Mulliken, HF_ChelPG,HF_Mulliken,PBE_Mulliken,PBE_ChelPG)

### add charges
__g.add_charges(method, charges)__ allows to add an entry to the charge dictionary. charges can be an array or a list/tuple.

### charge dipole
__g.get_charge_dipole(method, charge=0, dip_unit="au")__ returns the dipole in [dip unit]. For charged molecules, the charge must be specified. In such case the function returns the dipole in the so-called center of charge, i.e. the non-weighted average **r**, divided by Natoms*charge. This is the convention for most quantum chemistry software.

## Other
### copy
g.copy() allows to get a copy of the geom object
### inherit optionals
 g.inherit_optionals(g2), sets all attributes expect atoms, coords, and coord_unit to those of g2. Useful for Force-Field charges with different coords.
