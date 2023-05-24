# QuCF
The `QuCF` constructs and emulates a quantum circuit from a `.oracle` file.

## Input file 
The input file, `[name].oracle`, is a plain text file. 
Comments are indicated by the `//` symbol.  
The least significant qubit is placed at the bottom of a quantum circuit, and it is the rightmost qubit in the state vector.

A quantum circuit can have several registers.
Register size is the number of qubits in this register.
The first added register is the most significant, this register is placed at the top of a circuit.

