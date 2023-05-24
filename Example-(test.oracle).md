```
// Assume this text is saved in a file called test.oracle.
// To generate and emulate the circuit described here, type in shell:
//              [dir-to-QuCF]/build_qucf/QuCF test ./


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
        // a circuit A with two registers, reg_x (with nx qubits) and reg_y (with 5 qubits): reg_x is an ancilla register; 
	A   2 reg_x <nx> 1 reg_y 3 0

        // a circuit B with a single register reg_z, where there are three qubits.   
	B   1 reg_z 3 1                
END_CIRCUITS_DECLARATION


// the circuit whose output quantum state will be generated:
MAIN_CIRCUIT   A        
        INPUT_STATE  0                  // zero input state;
	INPUT_STATE  2 reg_x 1 reg_y 0  // input state where reg_x = |1> = |0001> (nx = 4), reg_y = |0> = |000>
	INPUT_STATE  2 reg_x 6 reg_y 2  // reg_x = |6> = |0110>, reg_y = |2> = |010>
END_MAIN_CIRCUIT


// description of the circuit B;
CIRCUIT_STRUCTURE B  
	gate X  reg_z 2 end_gate
	gate X  reg_z 1      control reg_z 2 end_gate
	gate H  reg_z 4      control reg_z 2 end_gate
	gate Rx reg_z 1 3.14 control reg_z 4 end_gate
END_CIRCUIT_STRUCTURE


// description of the circuit A;
CIRCUIT_STRUCTURE A  
	icircuit B 1 reg_x 14  control reg_x 1 ocontrol reg_y 4 end_circuit
END_CIRCUIT_STRUCTURE
```