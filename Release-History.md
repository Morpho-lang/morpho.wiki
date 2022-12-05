## v0.5.5, Dec 5 2022
(See releasenotes/version-0.5.5 for details) 
* Significantly improved performance, particularly on mesh generation. 
* Improved manual and new developer's guide. 
* New developer tools, including a debugger and profiler. 
* Improvements to linear algebra functionality.
* Mixins.

## v0.5.4, Oct 3 2022
(See releasenotes/version-0.5.4 for details) 
* Morphoview now supports text rendering. The `graphics`, `plot` and `povray` modules have been updated to support this, including new `ScaleBar` and `plotmeshlabels`. 
* Meshtools extensively revised, including new `MeshPruner` class to coarsen meshes. 3D refinement now supported. Improved refinement of Selections. 
* Variadic functions can accept variable numbers of parameters. 
* New `System` class will become a repository for new system-related functionality. 
* Many bugfixes. 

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