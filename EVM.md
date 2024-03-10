## Block encoding
Encoding of 1D-1D linear electrostatic kinetic plasma problem.
The circuit of the BE oracle can be found in the file `BE.oracle` [in this folder](https://github.com/QuCF/QuCF/blob/main/simulations/EVM).
To compute the D matrix, one needs to comment the line:
```
circuit  OH -1   end_circuit
```
in the description of the circuit `U_BE` in the file `BE.oracle`.


The implementation of the block encoding via data compression can be found [here](https://github.com/QuCF/scripts-py/blob/main/jupyter-notebooks/EVM/constructor-FF.ipynb).
Other parameters for the BE oracle are computed [here](https://github.com/QuCF/scripts-py/blob/main/jupyter-notebooks/EVM/parameters-for-profile-submatrices.ipynb).