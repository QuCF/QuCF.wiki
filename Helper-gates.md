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



### Compression [gadget](https://quantum-journal.org/papers/q-2023-03-20-955/)
```
gate CompressionGadget [gadget_name] [counter_qubits] [U] [qubits_U] <N_mult> [flag_step_output] end_gate
```
Here, `gadget_name` is a unique arbitrary name of the gadget.
The qubits `qubits_A` contain state and ancilla qubits to which the operator (subcircuit) `U` is applied.
If the operator `U` block-encodes a matrix `A`, then the compression gadget computes a product of `N_mult` matrices `A`.
The action of the product on the initial state is entangled with the zero state on the ancillae of `U` and with the zero state on the qubits `counter_qubits`.
The bit with the highest priority in `counter_qubits` is used for inner computations (to implement an adder).
Here, the size of `counter_qubits` is `nc >= log2(N_mult) + 1`.

First, the compression gadget applies the adder `+N_mult` to the `counter_qubits`.
Then, applies `U` to `qubits_U`.
After that, it applies a decrementor `-1` to `counter_qubits` if the ancilla qubits in `qubits_U` are in the zero state.
The last two steps are repeated `N_mult` times.

If `U` contains `Rc_gadget` gate(s), then during an `i-th` application of `U` within the gadget, `Rc_gadget = Rc(az[i],ay[i])`.

If `flag_step_output = 1`, than the code saves (to `_OUTPUT.hdf5` file) the quantum state after each call to the operator `U` within the gadget.



## Rc gate in a gadget
```
gate Rc_gadget [target_qubit] [counter_qubits] [filename_angles] end_gate
```
This is a gate which is activated within a compression gadget.
If `Rc_gadget` is within a compression gadget, it applies `Rc(az[ig], ay[ig])` to the `[target_qubit]` where `ig` is an integer index encoded as a bitstring in the `counter_qubits`.
The angles `az[ig]` and `ay[ig]` for each `ig` should be provided in the `[filename_angles].hdf5` file.
One can see the structure of a typical file `[filename_angles].hdf5` in the file `RC_TEST.hdf5` in this [folder](https://github.com/QuCF/QuCF/tree/main/tests/compression-gadget).