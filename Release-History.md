## v0.5.3, May 4 2022
* Support for complex numbers via a `Complex` class. 
* Meshslice module enables taking a slice through a `Mesh` and associated `Field` objects. 
* Improved `File` class. 
* Many bugfixes.
* Apple M1 support.

## v0.5.2, Mar 1 2022
* New `meshgen` module to create meshes in 2D and 3D.
* New `delaunay` module to create Delaunay triangulations in arbitrary dimensions.
* New `vtk` module to load and save meshes and fields in VTK legacy format. 
* `List`, `Array` and `Matrix` slices (e.g. `a[0..5]` means elements 0 to 5 of a list) 
* Minor improvements to apply, min, max and bounds functions. 
* Code improvements to facilitate future expansion of Morpho. 
* Numerous bugfixes. 

## v0.5.1, Feb 1 2022
* Improvements to error handling:
  - Programs can now generate errors with the Error class.
  - Programs can handle errors that occur with try/catch.
* FloryHuggins functional added for hydrogel simulations.
* POVray module supports transparency.
* Improvements to arrays.
* Various bugfixes.