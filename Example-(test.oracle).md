```
// Assume this text is saved in a file called `test.oracle`.
// To generate and emulate the circuit described here, type in shell:
//              [dir-of-QuCF]/build_qucf/QuCF test ./


CONSTANTS
	nx  4   
END_CONSTANTS


OPTIONS
	sel_compute_output all  // compute all states (where ancillae are zero and nonzero);
	sel_print_output   all  // print all computed states to the consol;
	flag_circuit 1          // generate a .circuit file for each circuit;
	flag_tex     1          // generate a .tex file each circuit
	tex_CL  4               // if a circuit depth > tex_CL, split the circuit in the .tex file;
END_OPTIONS


CIRCUITS_DECLARATION
	A   2 x <nx> 1 y 3 0   // circuit A with two registers, x (with nx qubits) and y (with 5 qubits): x - ancilla register; 
	B   1 z 3 1            // circuit B with a single register z, where there are three qubits.
END_CIRCUITS_DECLARATION


MAIN_CIRCUIT   A        // circuit whose output quantum state will be generated
        INPUT_STATE  0          // zero input state;
	INPUT_STATE  2 x 1 y 0  // input state where x = |1> = |0001> (nx = 4), y = |0> = |000>
	INPUT_STATE  2 x 6 y 2  // x = |6> = |0110>, y = |2> = |010>
END_MAIN_CIRCUIT


CIRCUIT_STRUCTURE B  // description of the circuit B;
	gate X z 2 end_gate
	gate X z 1 control z 2 end_gate
	gate H z 4 control z 2 end_gate
	gate Rx z 1 3.14 control z 4 end_gate
END_CIRCUIT_STRUCTURE


CIRCUIT_STRUCTURE A //description of the circuit A;
	icircuit B 1 x 14 control x 1 ocontrol y 4 end_circuit
END_CIRCUIT_STRUCTURE
```