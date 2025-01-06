### Compression [gadget](https://quantum-journal.org/papers/q-2023-03-20-955/)
```
gate CompressionGadget [gadget_name] [counter_qubits] [U] [qubits_U] <N_mult> [flag_step_output] end_gate
```
Here, `gadget_name` is a unique arbitrary name of the gadget.
The qubits `qubits_A` contain state and ancilla qubits to which the operator (subcircuit) `U` is applied.
If the operator `U` block-encodes a matrix `A`, then the [compression gadget](https://arxiv.org/abs/2208.06941) computes a product of `N_mult` matrices `A`.
The action of the product on the initial state is entangled with the zero state on the ancillae of `U` and with the zero state on the qubits `counter_qubits`.
The bit with the highest priority in `counter_qubits` is used for inner computations (to implement an adder).
Here, the size of `counter_qubits` is `nc >= log2(N_mult) + 1`.

First, the compression gadget applies the adder `+N_mult` to the `counter_qubits`.
Then, applies `U` to `qubits_U`.
After that, it applies a decrementor `-1` to `counter_qubits` if the ancilla qubits in `qubits_U` are in the zero state.
The last two steps are repeated `N_mult` times.

If `U` contains `Rc_gadget` gate(s), then during an `i-th` application of `U` within the gadget, `Rc_gadget = Rc(az[i],ay[i])`.

If `flag_step_output = 1`, than the code saves (to `_OUTPUT.hdf5` file) the quantum state after each call to the operator `U` within the gadget.