## Phase Estimation
```
gate PE [target_qubits_of_A] [A] [INIT] [reg-y] end_gate
```
- `[A]` is the name of an operator (circuit) whose eigenphase $\phi_A$ should be computed. 
- The pattern `[target_qubits_of_A]` specifies the qubits on which the circuit `[A]` is placed.
- `[INIT]` is the name of the circuit which prepares an eigenstate corresponding to $\phi_A$.
- The circuits `[A]` and `[INIT]` must be declared in [`CIRCUITS_DECLARATION`](https://github.com/QuCF/QuCF/wiki/Section-CIRCUITS_DECLARATION) and described in [`CIRCUIT_STRUCTURE`](https://github.com/QuCF/QuCF/wiki/Section-CIRCUIT_STRUCTURE).
- The pattern `[reg-y]` specifies the qubits where information about $\phi_A$ will be saved.
    - Each bitstring of the qubits specified by the pattern`[reg-y]` encodes an integer `y`. 
    - The bitstring with the highest amplitude encodes `y` related to $\phi_A$.
- Once, the integer `y` is measured, the eigenphase $\phi_A$ can be computed in the following way</br>
$\phi_A = 2\pi y/2^{n_y}$</br>
where $n_y$ is the number of qubits in `[reg_y]`.