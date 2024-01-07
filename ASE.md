## Block encoding
Encoding of 1D-1D linear kinetic plasma problem for modeling Anomalous Skin Effect (ASE) is considered.
The circuit of the BE oracle can be found in the file `BE.oracle` [in this folder](https://github.com/QuCF/QuCF/blob/main/simulations/ASE).
To compute the D matrix, one needs to comment the line:
```
circuit  OH -1   end_circuit
```
in the description of the circuit `U_BE` in the file `BE.oracle`.