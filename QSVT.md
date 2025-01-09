### Quantum Singular Value Transformation ([QSVT](https://arxiv.org/abs/1806.01838)) and Quantum Signal Processing ([QSP](https://quantum-journal.org/papers/q-2019-07-12-163/))
```
gate QSVT [name] [qsvt-ancillae] [BE-circuit-name] [BE-qubits] end_gate
```

The lower-case version of `[name]` is the unique name of a described QSVT circuit. 
- The name of an `.hdf5` file where the QSVT angles are saved must be defined in a separate text file called `[name].qsvt`.
- The text file `[name].qsvt` looks like
```
    filename_angles [file-name-with-angles]
    n_repeat  [times-to-repeat]
```
- The `.hdf5` file `[file-name-with-angles]` can be prepared by using this [procedure](https://github.com/QuCF/QuCF/wiki/Computing-QSVT-angles) for the QSVT angles or this [procedure](https://github.com/QuCF/QuCF/wiki/QSP%E2%80%90Ham%E2%80%90angles) for the QSP angles.
- The statement `n_repeat  [times-to-repeat]` is optional.
- For the QSP Hamiltonian simulations, the integer `[times-to-repeat]` indicates how many times the QSP circuit must be repeated.

The pattern `[qsvt-ancillae]` specifies ancillary qubits necessary to construct the QSP or QSVT circuit **without** taking into account the ancillary qubits necessary for constructing the block-encoding oracle used by the QSP/QSVT circuit.
- For QSP,  `[qsvt-ancillae]` must specify `2` qubits.
- For QSVT, `[qsvt-ancillae]` must specify `1` qubit.

`[BE-circuit-name]` is the name of the circuit where the block-encoding oracle is defined.
- This circuit must be declared in [`CIRCUITS_DECLARATION`](https://github.com/QuCF/QuCF/wiki/Section-CIRCUITS_DECLARATION) and described in [`CIRCUIT_STRUCTURE`](https://github.com/QuCF/QuCF/wiki/Section-CIRCUIT_STRUCTURE).
- The pattern `[BE-qubits]` specifies the qubits on which the block-encoding oracle is placed.
- The ancillae `[qsvt-ancillae]` must correspond to more significant qubits than the qubits `[BE-qubits]`.

An example of a QSVT circuit for matrix inversion can be found [here](https://github.com/QuCF/QuCF/wiki/Example:-matrix-inversion). 