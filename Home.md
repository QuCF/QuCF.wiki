# QuCF
The `QuCF` constructs and emulates a quantum circuit from a `.oracle` file.

## Assumptions
* The qubit with the lowest priority is placed at the bottom of the circuit.
* It is assumed in the code that ancillae (local within an oracle or global within the whole circuit) have higher priority than state qubits.
* The order of qubits (registers) within [register pattern](https://github.com/QuCF/QuCF/wiki/Register-pattern) is not taken into account since the corresponding qubits within the pattern are sorted afterwards.

## Input file 
The input file, `[name].oracle`, is a plain text file. 
Comments are indicated by the `//` symbol.  
The least significant qubit is placed at the bottom of a quantum circuit, and it is the rightmost qubit in the state vector.

A quantum circuit can have several registers.
Register size is the number of qubits in this register.
The first added register is the most significant, this register is placed at the top of a circuit.

