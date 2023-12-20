## Incrementor and Decrementor

```
gate incrementor [target_qubits] [control] end_gate
gate decrementor [target_qubits] [control] end_gate
```
Increment/decrement the integer encoded within the qubits `[target_qubits]` (which are expressed as the [register pattern](https://github.com/QuCF/QuCF/wiki/Register-pattern)): e.g., `|0101>` becomes `|0110>` or `|0101>` becomes `|0100>`.
Synonyms: `adder1`, `subtractor1`.
Similarly, one can use adder2, adder3 (or subtractor2, subtractor3) to add (subtract) 2 or 3. 


## Adder of a fixed unsigned integer
```
gate AdderFixed [target_qubits] <predefined_uint> [carry_qubit] end_gate
```
Add the unsigned integer `<predefined_uint>` to the unsigned integer encoded in the qubits `[target_qubits]`. The gate writes the result back to `[target_qubits]` and to the carry qubit `[carry_qubit]`.
This is a slightly modified version of the adder presented in Ref. [[7]](https://github.com/QuCF/QuCF/wiki/References).

## Subtractor of a fixed unsigned integer
```
gate SubtractorFixed [target_qubits] <predefined_uint> [sign_qubit] end_gate
```
Subtract `<predefined_uint>` from the unsigned integer encoded in `[target_qubits]`. The gate writes the result back to `[target_qubits]`. 
The qubit `[sign_qubit]` is inverted if the resulting difference is negative.
The implementation of the gate is based on the `AdderFixed` (see Ref. [[7]](https://github.com/QuCF/QuCF/wiki/References)).

## Comparator with a fixed unsigned integer
```
gate ComparatorFixed [target_qubits] <predefined_uint> [qus_comp] end_gate
```
The `[qus_comp]` must consist of two qubits.
Inverts the most significant qubit in `[qus_comp]` if `<predefined_uint>` is strictly larger than the unsigned integer encoded within `[target_qubits]`. 
The qubits `[target_qubits]` and the less significant qubit in `[qus_comp]` (which is used for the computation within the gate) are left untouched.

The implementation of the gate is based on the `SubtractorFixed` (see Ref. [[7]](https://github.com/QuCF/QuCF/wiki/References)).

## Adder
```
gate adder [target_qubits_v1] [target_qubits_v2] [target_qubits_c] [control] end_gate
```
Add the unsigned integer `v1` encoded within the register `target_qubits_v1` to the unsigned integer `v2` (which is encoded in `target_qubits_v2`).
The sum `v1 + v2` is written to the qubits `[target_qubits_c[0], target_qubits_v2[:]]`, where the qubit `target_qubits_c[0]` stores the most significant bit of the sum.<br>
The three target registers must be of the same size.<br>

## Subtractor
```
gate subtractor [target_qubits_v1] [target_qubits_v2] [target_qubits_c] [control] end_gate
```
The subtractor computes the difference `uint2 - uint1`, where the unsigned integers `uint1` and `uint2` are encoded into the bitstrings in the qubits `[target_qubits_v1]`, `[target_qubits_v2]`, respectively.
The result is written to the qubits `[target_qubits_c[0], target_qubits_v2[:]]`
The three registers: `[target_qubits_v1]`, `[target_qubits_v2]` and `[target_qubits_c]`, - must be of the same size.
If the difference is negative, then the gate inverts the least significant qubit in the register `[target_qubits_c]`.

## Adder by using QFT
```
gate adder_qft [qs_v1] [qs_v2] [q_carry] [control] end_gate
```
Add uint stored in the qubits `qs_v2` to the one stored in `qs_v1`. 
`q_carry` is the carry qubit of the result. The result is written to the qubits `qs_v1` and the carry qubit `q_carry`.

## Subtractor by using QFT
```
gate subtractor_qft [qs_v1] [qs_v2] [q_sign] [control] end_gate
```
Subtract uint stored in the qubits `qs_v2` from the one stored in `qs_v1`: `v1` - `v2`.
The qubit `q_sign` is inverted if the resulting difference is negative.
The result is written to the qubits `qs_v1` and the sign qubit `q_sign`.


## Swap
Swap (exchange) states between two sets of qubits:
```
gate swap [qubit_set_1] [qubit_set_2] [control] end_gate
```

## Rc gate
`Rc(az, ay) = Ry(ay).Rz(az)` can be used to encode a complex value `cos(ay/2)*exp(-i*az/2)`.
```
gate Rc [target_qubits] <az> <ay> [control] end_gate
```
Here, `<az>`, `<ay>` are constants that can be defined in the [CONSTANTS section](https://github.com/QuCF/QuCF/wiki/Section-CONSTANTS) or written directly as numbers.

## Rc gate in a gadget
```
gate Rc_gadget [target_qubit] [counter_qubits] [filename_angles] [control] end_gate
```
This is a gate which is activated within compression gadget.
If within compression gadget, this gate applies `Rc(az[ig], ay[ig])` to the `target_qubit` where `ig` is an integer index encoded as a bitstring on the `counter_qubits`.
The angles should be provided in the `[filename_angles].hdf5` file.

## Compression gadget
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



## Quantum Fourier Transform
```
gate Fourier [target_qubits] [control] end_gate
```

Here, `[target_qubits]` are the qubits where the QFT circuit will be placed.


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


### QSVT
The gate constructs a Quantum Singular Value Transformation circuit:
```
gate QSVT [name] [qsvt-ancillae] [BE-circuit-name] [BE-qubits] [control] end_gate
```
Here, the lower-case version of `[name]` is the unique name of the QSVT circuit. The QSVT parameters such as the `.hdf5` file name where the QSVT angles are given, are defined in a separate file called `[name].qsvt`, which is a simple text file:
```
filename_angles [file-name-with-angles]
```
The `.hdf5` file `[file-name-with-angles]` should indicate the QSVT type (`matrix-inversion`, `hamiltonian-sim` etc.) and include the corresponding QSVT angles, as well as the QSVT parameters (QSVT approximation error, condition number for `matrix-inversion`, simulation time `hamiltonian-sim` etc.).
The QSVT angles can be calculated e.g., by using [QSPPACK](https://github.com/qsppack/QSPPACK).

`[qsvt-ancillae]` - an ancilla (given as [register pattern](https://github.com/QuCF/QuCF/wiki/Register-pattern)) where the QSVT single rotations are placed, and if necessary, an ancilla used to perform the Linear Combination of Unitaries (LCU) to construct an arbitrary (without definite parity) polynomial.

`[BE-circuit-name]` is the name of the circuit where the block-encoding oracle is defined (e.g., where the system Hamiltonian is encoded to perform the QSVT Hamiltonian simulation).
The circuit `[BE-circuit-name]` must be defined in the same `.oracle` file and described prior to the QSVT gate.  

`[BE-qubits]` qubits (given as [register pattern](https://github.com/QuCF/QuCF/wiki/Register-pattern)) where the block-encoding oracle is placed.
These qubits include input qubits where the initial input state must be encoded and ancilla qubits necessary for the block encoding of the system matrix.
All ancilla qubits must be more significant than (in the circuit, must be above of) the input qubits.
The ancillae `[qsvt-ancillae]` must be more significant than the qubits `[BE-qubits]`.


### QSP-based Linear Combination of Hamiltonian Simulations (LCHS)
```
gate LCHS_QSP [U_t_step]  [target_qubits_U] <Nt> [Ow] [target_qubits_Ow] end_gate
```
The [QSP](https://quantum-journal.org/papers/q-2019-07-12-163/)-based 
[LCHS](https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.131.150603) is 
an algorithm used to perform Hamiltonian simulations (modeling of initial-value problems) with non-Hermitian Hamiltonians where the modeling of short time intervals is performed by using the original fully-coherent [Quantum Signal Processing](https://quantum-journal.org/papers/q-2019-07-12-163/).
Due to the full coherence, the QSP-based LCHS does not need compression gadgets.
The LCHS represents a weighted sum of short-time-interval Hamiltonian simulations and is implemented as Linear Combination of Unitaries (LCU) circuit.

Here, the oracle `[U_t_step]` sitting on `[target_qubits_U] ` is the operator implementing Hamiltonian simulation of a single short time. 
The oracle `[U_t_step]` should contain also the selector for the LCU.
The integer `<Nt>` is the number of short time intervals. 
The oracle `[Ow]` sitting on `[target_qubits_Ow]` is the operator computing the weights of the LCU.

Both the oracle `[U_t_step]` and `[Ow]` sit on some register `rk` which encodes indices of the sum calculated by the LCU.
The register `rk` in the oracle `[Ow]` should be indicated as a non-ancilla register in the [CIRCUITS_DECLARATION](https://github.com/QuCF/QuCF/wiki/Section-CIRCUITS_DECLARATION) section.
The register `rk` in the oracle `[U_t_step]` should be indicated as an ancilla register.




