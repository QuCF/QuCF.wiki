# QuCF
The `QuCF` framework constructs and emulates quantum circuits described in `.oracle` (text) files.

## Input file 
* The input file, `[name_pr].oracle`, is a plain text file. 
* Comments are indicated by the symbol `//`.  
* This file has several sections describing constants, output options, quantum circuits, etc.
* Several quantum circuits can be described in the same `.oracle` file but only one is simulated. 
* A quantum circuit can be used as a subcircuit (block, oracle) of another circuit.
* The qubits which should be addressed by a gate within a register are described using the so-called [register pattern](https://github.com/QuCF/QuCF/wiki/Register-pattern).

## Output files
* Data (i.e. output quantum states, brief description of declared circuits, input data, etc.) are returned in the `[name_pr]_OUTPUT.hdf5` file.
* `QuCF` can also generate `.tex` files containing the saved structures of the described circuits. 


## Assumptions
* The qubit with the lowest priority (the least significant qubit) is located at the bottom of the circuit, and it is the rightmost qubit in the state vector.
* It is assumed in the code that ancillary qubits have higher priority than state qubits.
* The order of qubits (registers) within [register pattern](https://github.com/QuCF/QuCF/wiki/Register-pattern) is not taken into account, i.e. the qubits within the pattern are sorted automatically.
* A quantum circuit can have several registers.
* The register size refers to the number of qubits in the register.
* The first added register is the most significant and it is placed at the top of the circuit.
* It is assumed that ancillary qubits have higher significance than non-ancillary qubits.
In other words, ancillary qubits should always be placed at the top of a circuit. 






