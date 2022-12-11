This page describes some of the features we're planning for future releases. 

# Next major version (0.6.0)

## Areas of focus
1. Error Handling
1. Language Features
1. Debugger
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
* [X] Improve import 
* [X] Mixins [class ... is ... with]

## Debugger

* [X] Properly support modules
* [X] Single stepping 
* [X] Set and remove breakpoints
* [X] Print expressions
* [X] Set expressions

## Performance

* [X] Profiler.
* [ ] Parallelization of force and energy calculations. 
* [X] Low-level tuning of the VM
  * [X] Test performance of redesigned instruction set eliminating constant flags. 
  * [X] Alternative call procedure to reduce register wipes. 
* [X] Optimizer
  * [X] Various code transformations
  * [ ] Conversion of method calls to function calls where the class is unambiguous
  * [ ] Moving properties to slots to avoid dictionary lookup
  * [ ] Additional opcodes, e.g. test-and-branch instructions to improve performance 
* [X] A System class. 

## Geometry

* [ ] Provide orientation information for meshes
* [ ] Support for multiple types of element and discretization.
* [X] Mesh pruning.
* [X] Support for volume integration
* [ ] Stability eigenanalysis
* [ ] Faster and more robust optimization algorithms
* [X] A mesh generator 
* [X] Delaunay triangulations

## Code cleaning

* [X] Improve code modularity by defining new objects types through a common interface. This would
simplify object.c considerably

## Morphoview improvements

* [X] Text support.
* [X] Improved graphics module to support text 

***

# Future versions

* [ ] GPU accelerated algorithms.
* [ ] Sub-virtual machines, promises etc. 
* [ ] Multiple dispatch.
* [ ] Multiple return values.
* [ ] Switch statements (maybe?)
* [ ] Map/table/sum (maybe?)
* [ ] Improvements to Linear Algebra [complex matrices, additional Sparse formats etc.]
* [ ] Support for Multivector arithmetic.
* [ ] Permit compilation with alternative libraries such as Librsb Intel math kernel libraries and PetSc.
* [ ] Jupyter interface.
* [ ] Interface debugger with VSCode.
* [ ] A more modular integrator. 
* [ ] Dynamically linked extensions compiled in C, loaded with import and compiled with headers. 
  * [ ] libcurl 
  * [ ] zeromq 
  * [ ] Transpile morpho functions to C and dynamically bind.
* [ ] Package versioning 
* [ ] Simple package manager 
* [ ] Plotting library; More sophisticated graphics.
* [ ] 2D plots
* [ ] VR integration in morphoview
* [ ] Morphoview interactivity. In order to do this, morpho must link with morphoview over ZeroMQ
* [ ] More control over shading. Ability to choose per vertex (interpolated) or per element (flat) shading.
