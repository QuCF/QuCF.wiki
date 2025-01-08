## Elementary gates
One can use elementary single-target gates such as Hadamard, Pauli, phase, and rotation gates.
```
gate H [target-qubit(s)] end_gate

gate X [target-qubit(s)] end_gate
gate Y [target-qubit(s)] end_gate
gate Z [target-qubit(s)] end_gate

gate Phase     [target-qubit(s)] <theta> end_gate
gate PhaseZero [target-qubit(s)] <theta> end_gate

gate Rx [target-qubit(s)] <phi> end_gate      // Rx(phi)
gate Ry [target-qubit(s)] <phi> end_gate      // Ry(phi)
gate Rz [target-qubit(s)] <phi> end_gate      // Rz(phi)
```
Here, 
- `[target-qubit(s)]` is a [register pattern](https://github.com/QuCF/QuCF/wiki/Register-pattern) indicating the target qubit of the gate;
    - if `[target-qubit(s)]` indicates several qubits, the gate is placed at each of these qubits;
- `PhaseZero` changes the phase of the zero state of the target qubit while `Phase` changes the phase of the unit state,
    - these gates use the rotation `exp(i theta)`.
- `<theta>` and `<phi>` are real scalars that, for example, can be defined in the section [`CONSTANTS`](https://github.com/QuCF/QuCF/wiki/Section-CONSTANTS).


## Swap
The gate exchanges states between two sets of qubits:
```
gate swap [qubit_set_1] [qubit_set_2] end_gate
```

## Rc gate
`Rc(az, ay) = Ry(ay).Rz(az)` 
 - e.g., can be used for encoding a complex amplitude `cos(ay/2)*exp(-i*az/2)`.
```
gate Rc [target_qubits] <az> <ay> [control] end_gate
```
Here, `<az>` and `<ay>` are real scalars that can be defined in the section [`CONSTANTS`](https://github.com/QuCF/QuCF/wiki/Section-CONSTANTS).