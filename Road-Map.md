This page describes some of the features we're planning for future releases. 

# Next major version (0.6.0)

## Areas of focus
1. Error Handling
1. Language Features
1. Performance
1. Geometry
1. Interface
1. Code cleaning
1. Morphoview improvements

***

## Error Handling

* [X] User-defined error handles.
* [X] Raising errors from within user code.
* [X] try...catch to handle errors from within user code.
* [X] Improve re-entrant use of the VM with respect to errors.

## Language Features

* [X] Variadic arguments in user code such as 
`fn foo(a,b... , option = 1)`
where b is a variadic argument. The argument b would work like a list in user code.
* [X] Improve Array implementation.
* [X] List and Array slices using Range objects.
* [X] Mutually recursive functions 
* [X] Support for Complex Numbers
* [ ] Improve import 
* [ ] Switch statements
* [ ] Map/table/sum
* [ ] Mixins [class ... is ... with]

## Debugger

* [X] Properly support modules
* [ ] Single stepping 
* [ ] Set and remove breakpoints
* [ ] Print expressions
* [ ] Set expressions
* [ ] Ultimately interface with VSCode

## Performance
* [ ] GPU accelerated algorithms 
* [ ] Parallelization of force and energy calculations. 
* [X] Low-level tuning of the VM
  * [X] Test performance of redesigned instruction set eliminating constant flags. 
  * [X] Alternative call procedure to reduce register wipes. 
* [ ] Optimizer
  * [ ] Various code transformations
  * [ ] Conversion of method calls to function calls where the class is unambiguous
  * [ ] Moving properties to slots to avoid 
  * [ ] Additional opcodes, e.g. test-and-branch instructions to improve performance 
* [ ] A System class. 
  * [ ] Dynamically link packages compiled in C. Extensions should be writable with a simple morpho.h
header file provided as part of the installation.

## Geometry
* [ ] Provide orientation information for meshes
* [ ] Support for multiple types of element and discretization.
* [ ] Mesh pruning.
* [ ] A more modular integrator and support for volume integration
* [ ] Stability eigenanalysis
* [ ] Faster and more robust optimization algorithms
* [X] A mesh generator 
* [X] Delaunay triangulations

## Code cleaning
* [X] Improve code modularity by defining new objects types through a common interface. This would
simplify object.c considerably

## Morphoview improvements
* [ ] More control over shading. Ability to choose per vertex (interpolated) per element (flat) shading.
* [ ] Compact commands for commonly used primitives. Provision of, e.g., spheres and cylinders, that
are commonly used in morpho
* [ ] Text support.

***

# Future versions

* [ ] Sub-virtual machines, promises etc. 
* [ ] Transpile morpho functions to C and dynamically bind.
* [ ] Support for Multivector arithmetic.
* [ ] Jupyter interface.
* [ ] Plotting library; More sophisticated graphics.
* [ ] 2D plots
* [ ] Permit compilation with alternative libraries such as Librsb Intel math kernel libraries and PetSc.
* [ ] VR integration in morphoview
* [ ] Morphoview interactivity. In order to do this, morpho must link with morphoview over ZeroMQ
