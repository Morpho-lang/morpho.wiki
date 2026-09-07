# Roadmap

Morpho 0.6.x will continue to extend the range of problems morpho can solve, provide improved performance, and convert the code to a more modular structure. We aim to release a new version quarterly. To create 0.6 we have separated morpho into a shared library, hosted in this repository, and a separate [terminal app](https://github.com/Morpho-lang/morpho-cli), which allows morpho to be used in more ways. We expect to simplify the library by moving core functionality out into extensions. 

Below are some of our goals for the 0.6.x series: 

Contributions are welcome! Please suggest desirable new features via the Issue tracker above, and refer to [the contributor guide](https://github.com/morpho-lang/morpho).

## Language Features

* [X] Type checking and type inference in the compiler. (0.6.4)
* [X] Multiple dispatch. (0.6.1)
* [ ] Formatting as part of string interpolation syntax.
* [ ] Add named properties to classes.
* [X] Obviate need for `self` as part of method calls. (0.6.3)
* [ ] Switch statements.
* [X] Ternary operator. (0.6.2)
* [ ] Improve iterators.

## Additional Features

* [X] Complex matrices and other storage schemes. (0.6.4)
* [X] Extend Fields to enable complex matrices. (0.6.5) 
* [ ] Half-Edge mesh structure.
* [X] Support for multiple types of element and discretization. (0.6.3)
* [X] CG3 discretization. (0.6.4)
* [X] integrand() should return a Field. (0.6.5)
* [X] Hessians. (0.6.4)
* [ ] Support for parallelization.

## User Experience

* [ ] Additional installation options, e.g. `apt`, `conda`.
* [X] A native Windows version. [In progress: see PR #298] (0.6.4)
* [X] Package versioning. [Uses GitHub tags] (0.6.4)
* [X] Package manager. See the [morphopm repository](https://github.com/morpho-lang/morpho-morphopm)
* [ ] Improved interface for stability eigenanalysis.
* [X] Jupyter interface. See the [xeus-morpho](https://github.com/morpho-lang/xeus-morpho) project. 
* [ ] Interface debugger with VSCode.

## Developer Experience

* [ ] Improve debugger to allow calling functions and evaluating expressions.
* [ ] Clean and improve the morpho API to enhance embeddability and writing extensions.
* [ ] Allow optional arguments in morpho_call.
* [ ] Allow extensions to load other extensions.
* [ ] Allow extensions to check compatibility.
* [ ] Improve standard classes. [In progress from 0.6.4]

## Modularization

* [ ] Move functionals, and potentially the computational geometry library, into an extension. (0.6.5 modernizes the geometry library to allow this)
* [ ] Move non-core bundled modules (e.g. the VTK module) into extensions. (0.6.5 begins to do this: some modules are deprecated, others will be maintained in parallel but use raises a warning)

## Minor Features

* [X] Enable use of keywords as property and method labels. (0.6.2)
* [X] Star, closure and link methods for Selection. (0.6.5; included in meshtools module)

## Performance

* [X] New optimization module implementing quasinewton, etc. [see separate GitHub repository](https://github.com/morpho-lang/morpho-optimize4)
* [X] Resurrect bytecode optimizer as an extension and incorporate data flow analysis. [see separate Github repository](https://github.com/morpho-lang/morpho-bytecodeoptimizer) (0.6.4) - remains in development.
* [ ] Add slots to classes and instances (ties into names properties on classes)
* [ ] Permit parallelization in morpho, e.g. through map. 

## Bug fixes

* [X] Fix Range class. (0.6.2)
* [X] Redesign CALL opcode to enable automated checking of positional arguments. (0.6.2)

## Extensions

* [X] More sophisticated graphics. (0.6.5 graphics rewrite)
* [X] libcurl. Package available on the [morpho-curl repository](https://github.com/morpho-lang/morpho-curl)
* [X] zeromq. Package available on the [morpho-zeromq repository](https://github.com/morpho-lang/morpho-zeromq)
* [ ] GPU acceleration.

## Morphoview 

* [X] More flexible shading model. (0.6.5)
* [X] Improve API to facilitate less bandwidth. (0.6.5)
* [X] Interactivity using ZeroMQ. (0.6.5)
* [ ] AR integration in morphoview or via separate app.

## Future ideas (beyond the 0.6 series)

* Plotting library
* Images 
* Multivectors
