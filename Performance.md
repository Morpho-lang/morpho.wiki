* Permit compilation with alternative libraries such as Librsb Intel math kernel libraries and PetSc.
* Use pthreads to parallelize force and energy calculations as well as offer sub-virtual machines.
* Add slots to instances so that lookup can be done swiftly where the property is unambiguous.
* Low-level tuning of the VM
* * Is it advantageous to eliminate the register/constant flags and hence gain more opcodes?
* * Are BLT, BEQ, BLE instructions beneficial?
* Optimizer
* * Repeated expressions
* * Conversion of method calls to function calls where the class is unambiguous
* Dynamically loaded packages compiled in C. Extensions should be writable with a simple morpho.h
header file provided as part of the installation.
* Transpile morpho functions to C and dynamically bind.
