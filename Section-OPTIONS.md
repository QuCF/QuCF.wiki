Section where the user indicates necessary output files, output data and what to print on the screen.
MUST BE BEFORE the [section CIRCUITS_DECLARATION](https://github.com/QuCF/QuCF/wiki/Section-CIRCUITS_DECLARATION).

```
OPTIONS              
   sel_compute_output all 
   sel_print_output  all  
   flag_circuit 1         
   flag_tex     1         
   tex_CL  10
   flag_matrix 1   

   flag_output_qsp    1
   flag_output_gadget 1
END_OPTIONS            
```

Selectors `sel_compute_output` and `sel_print_output` can be `none`, `all` or `zero-ancillae`:<br>
- `none` print nothing (on the screen)/compute nothing; 
- `zero-ancillae` print/compute only the states where the most significant ancilla qubits are in the zero states;
- `sel_compute_output   all`  compute all output states; 
- `sel_print_output   all`  print all output states.

Be default,     `sel_compute_output  zero-ancillae`, `sel_print_output  none`.

Flag `flag_circuit`: if `1`, the code generates `.circuit` files. By default, `0`.

Flag `flag_tex`: if `1`, the code generates `.tex` files. By default, `0`.

Integer `tex-CL` is the length of each row in the `.tex` file. By default, `10`.

Flag `flag_matrix`: if `1`, construct a matrix, whose size is defined by the total number of non-ancilla qubits `n-na` as `N = 1 << n-na`.
It is assumed that all non-ancilla qubits are less significant than ancilla qubits. 
Each input state (bitstring) in the non-ancilla qubits encodes a row index of the matrix.
Bitstrings of output states in the non-ancilla qubits entangled with zero states in ancilla qubits encode column indices of nonzero matrix elements at the given row.
Matrix values are encoded into amplitudes of these states.

The flag `flag_output_qsp` is used to output data from QSP Hamiltonian simulations.
To output correct data from various QSP subcircuits, one should use different names for these subcircuits.

The flag `flag_output_gadget` is used to output data from compression gadget.
To output correct data from various compression gadgets, one should use different names for these gadgets.