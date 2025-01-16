Section `OPTIONS` specifies the data to be returned by QuCF. 
This section must appear before the [CIRCUITS_DECLARATION](https://github.com/QuCF/QuCF/wiki/Section-CIRCUITS_DECLARATION) section.

```
OPTIONS              
   sel_compute_output all 
   sel_print_output   all           
   flag_tex     1         
   tex_CL       10
   flag_matrix 1   
   flag_output_qsp    1
   flag_output_gadget 1
END_OPTIONS            
```

The selectors `sel_print_output`/`sel_compute_output` can be `none`, `all` or `zero-ancillae`:
- `none` print nothing (on the screen)/compute nothing; 
- `zero-ancillae` print/compute only the states where ancillary qubits are in the zero states;
- `all`  print/compute all output states; 
- by default, `sel_compute_output  zero-ancillae` and `sel_print_output  none`.

Flag `flag_tex`: 
- if `1`, QuCF generates `.tex` files which contain the structure of described circuits;
- by default, `0`.

Integer `tex-CL` is the length of each row in the `.tex` file. By default, `10`.

Flag `flag_matrix`: 
- if `1`, QuCF constructs a square matrix corresponding to the top left block of the circuit transposed unitary matrix;
- in other words, the returned matrix corresponds to the (nonunitary) matrix entangled with the zero states of ancillary qubits;
- the size of the returned matrix (i.e the number of rows) is determined by the total number of non-ancillary qubits;
- it is assumed that all non-ancillary qubits are less significant than ancillary qubits;
- REMARK: `flag_matrix 1` requires heavy computations.

The flag `flag_output_qsp` is used to output data from [QSP](https://github.com/QuCF/QuCF/wiki/QSVT) Hamiltonian simulations. 
To output correct data from various QSP subcircuits, one should use different names for these subcircuits.
By default, `0`.

The flag `flag_output_gadget` is used to output data from the [compression gadget](https://github.com/QuCF/QuCF/wiki/Compression-gadget).
To output correct data from various compression gadgets, one should use different names for these gadgets.
By default, `0`.