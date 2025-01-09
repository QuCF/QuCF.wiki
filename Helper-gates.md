## DirDec gate
```
gate DirDec [qt] [qcs] [selector] <Npars> <par1> <par2> ... <parN> end_gate
```
This operator encodes a function $F$ determined by the string `[selector]` into the amplitudes of the superposition of states of the target qubit `[qt]` and condition qubits `[qcs]`. 
- If the number of the condition qubits `[qcs]` is $n_c$, then the number of the function values is $N_c = 2^{n_c}$.
- The function values $F_i$ with $i = 0, 1,... (N_c-1)$ are computed using $N_c$ rotation gates, e.g. `Ry`, controlled by the condition qubits `[qcs]`.
- The states of the qubits `[qcs]` encode the integer index $i$.
- `<Npars>` is the number of parameters necessary to describe $F$.
- `<par(k)>` is the $k$-th parameter (e.g., a real value) where `k = 1,2,...<Npars>`.

The available options for `[selector]` can be found by looking for the variable `sel_prof` in the function `read_structure_dirdec` in the source file [`QCircuit.cpp`](https://github.com/QuCF/QuCF/blob/main/src/QCircuit.cpp).
- For instance, if `[selector] = linear`, then `DirDec` encodes a vector of $N_c$ values from `[par1]` to `[par2]` with the step `([par2] - [par1])` $/ (N_c - 1)$.
 
## SIN gate
```
gate SIN [t] <alpha0> <alpha1> [c] end_gate
```
The operator computes the values $\sin(x_j)$ where</br> 
    $x_j = \alpha_0 + j\, dx,\quad j = 0,1,2,\dots (N_x-1),\quad N_x = 2^{n_c}, \quad dx = 2\,\alpha_1/N_x$.
- The pattern `[t]` specifies the target qubit of the operator.
- The pattern `[c]` specifies the qubits which encode the index $j$.
- $n_c$ is the number of the qubits `[c]`.
- $\alpha_0$ and $\alpha_1$ are the real values `<alpha0>` and `<alpha1>`, correspondingly. 
- The operator returns $\eta_{\rm init}\sin(x_j)\ket{0}_t\ket{j}_c + \dots\ket{1}_t\ket{j}_c$ where $\eta_{\rm init}$ is the normalization factor which depends on the initialization of the circuit.


## Selector 
```
gate SelectorPower [selector-qubits] [name-U] [qubits-where-U-sits] end_gate
```
- The operator compute various powers of the subcircuit `[name-U]`.
- The powers of the operator are determined by the state of the qubits `[selector-qubits]` (for instance, see Fig 8c in [https://arxiv.org/abs/2410.03985](https://arxiv.org/abs/2410.03985)).