








## Quantum Fourier Transform
```
gate Fourier [target_qubits] [control] end_gate
```

Here, `[target_qubits]` are the qubits where the QFT circuit will be placed.


## DirDec gate
```
gate DirDec [qt] [qcs] [selector] [Npars] [par1] [par2] ... [parN]  [control] end_gate
```
This gate (subcircuit) encodes a function determined by the keyword `[selector]` into the amplitudes of the superposition of states of the target qubit `qt` and condition qubits `qcs`. 
If the number of the condition qubits `qcs` is `nc`, then the number of the function values is `Nc = 2^(nc)`.
The function values `F_i` with `i = 0, 1,... (Nc-1)` are computed using `Nc` rotation gates, e.g. `Ry`, controlled by the condition qubits `qcs`, whose states encode the integer index `i`.
Here, `[Npars]` is the number of parameters necessary to describe the chosen function `[selector]`, and `[park]` is the `k`-th parameter where `k = 1,2,...[Npars]`.

To know available keywords `[selector]`, see the function `read_structure_dirdec` in `QCircuit.cpp`.
For instance, if `[selector] = linear`, then `DirDec` encodes a vector of `Nc` values from `[par1]` to `[par2]` with the step `([par2] - [par1]) / (Nc - 1)`.
 
## SIN gate
```
gate SIN [anc-rotations] <alpha0> <alpha1> [condition-qubits]  [control] end_gate
```
Create the profile `sin(x)`, where `x_j = alpha0 + j*dx`, `j = [0, Nx-1]`, `Nx = 2^size([condition-qubits])`, `dx = 2*alpha1/Nx`.
The `sin(x)` is created by Ry gates sitting on the ancilla qubit `[anc-rotations]` (should be a single qubit) and conditioned by the qubits `[condition-qubits]`.
For the given integer `j` encoded as a bitstring in `[condition-qubits]`, the gate returns `sin(x_j)` as the amplitude of the state where the ancilla `[anc-rotations]` is in the zero state.
The qubits `[anc-rotations]` and `[condition-qubits]` are written as [register pattern](https://github.com/QuCF/QuCF/wiki/Register-pattern).


## Selector 
```
gate SelectorPower [selector-qubits] [name-U] [qubits-where-U-sits] end_gate
```
The gate creates powers of the operator (subcircuit) `name-U`.
The power of the operator is chosen by the integer encoded into the qubits `selector-qubits`.


## Phase Estimation
```
gate PE [target_qubits_of_A] [circuit_name_of_A] [circuit_name_of_INIT] [reg-y] [control] end_gate
```

The Phase Estimation (PE) operator calculates an eigenphase of the operator `A` and writes this phase down to the set of qubits `reg-y`.
Each bitstring in `reg-y` encodes an integer `y`. The bitstring with the highest amplitude encodes `y` related to the eigenphase of interest.
 
The eigenstate corresponding to the eigenphase of interest is prepared by the operator `INIT`.
The eigenphase can be calculated as 

`eigenphase = pi*y/2^ny,`

where `ny` is the number of qubits in `reg-y`.

`[target_qubits_of_A]` are the target qubits (written as the [register pattern](https://github.com/QuCF/QuCF/wiki/Register-pattern)) where the operator `A` seats.

`[circuit_name_of_A]` is the name of the circuit that describes the action of the operator `A`.

`[circuit_name_of_INIT]` is the name of the circuit that describes the action of the operator `INIT`.

`[reg-y]` are the qubits where the integer `y` is encoded.

The circuits `[circuit_name_of_A]` and `[circuit_name_of_INIT]` must be described in the same `.oracle` file, and their structure must be described BEFORE the creation of the phase estimation gate.

Make sure that the number of qubits in `[target_qubits_of_A]` corresponds to the number of qubits defined for the circuit `[circuit_name_of_A]` and `[circuit_name_of_INIT]` in the [declaration section](https://github.com/QuCF/QuCF/wiki/Section-CIRCUITS_DECLARATION).





