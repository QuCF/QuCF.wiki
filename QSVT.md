### Quantum Singular Value Transformation ([QSVT](https://arxiv.org/abs/1806.01838)) and Quantum Signal Processing ([QSP](https://quantum-journal.org/papers/q-2019-07-12-163/))
The gate constructs a Quantum Singular Value Transformation circuit:
```
gate QSVT [name] [qsvt-ancillae] [BE-circuit-name] [BE-qubits] [control] end_gate
```
Here, the lower-case version of `[name]` is the unique name of the QSVT circuit. The QSVT parameters such as the `.hdf5` file name where the QSVT angles are given, are defined in a separate file called `[name].qsvt`, which is a simple text file:
```
filename_angles [file-name-with-angles]
n_repeat  [times-to-repeat]
```
The `.hdf5` file `[file-name-with-angles]` should indicate the QSVT type (`matrix-inversion`, `hamiltonian-sim` etc.) and include the corresponding QSVT angles, as well as the QSVT parameters (QSVT approximation error, condition number for `matrix-inversion`, simulation time `hamiltonian-sim` etc.).
The QSVT angles can be calculated e.g., by using [QSPPACK](https://github.com/qsppack/QSPPACK).
For the `hamiltonian-sim`, the parameter `[times-to-repeat]` indicates how many times steps must be simulated, where each time step is computed by the QSP/QSVT angles defined in `[file-name-with-angles]` file.



`[qsvt-ancillae]` - an ancilla (given as [register pattern](https://github.com/QuCF/QuCF/wiki/Register-pattern)) where the QSVT single rotations are placed, and if necessary, an ancilla used to perform the Linear Combination of Unitaries (LCU) to construct an arbitrary (without definite parity) polynomial.

`[BE-circuit-name]` is the name of the circuit where the block-encoding oracle is defined (e.g., where the system Hamiltonian is encoded to perform the QSVT Hamiltonian simulation).
The circuit `[BE-circuit-name]` must be defined in the same `.oracle` file and described prior to the QSVT gate.  

`[BE-qubits]` qubits (given as [register pattern](https://github.com/QuCF/QuCF/wiki/Register-pattern)) where the block-encoding oracle is placed.
These qubits include input qubits where the initial input state must be encoded and ancilla qubits necessary for the block encoding of the system matrix.
All ancilla qubits must be more significant than (in the circuit, must be above of) the input qubits.
The ancillae `[qsvt-ancillae]` must be more significant than the qubits `[BE-qubits]`.