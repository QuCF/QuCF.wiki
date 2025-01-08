








## Quantum Fourier Transform
```
gate Fourier [target_qubits] [control] end_gate
```

Here, `[target_qubits]` are the qubits where the QFT circuit will be placed.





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





