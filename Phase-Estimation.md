## Phase Estimation
```
gate PE [target_qubits_of_A] [A] [INIT] [reg-y] end_gate
```
- `[A]` is the name of a unitary operator (circuit) whose eigenphase $\phi_A$ should be computed. 
- The pattern `[target_qubits_of_A]` specifies the qubits on which the circuit `[A]` is placed.
- `[INIT]` is the name of the circuit which prepares an eigenstate corresponding to $\phi_A$.
- The circuits `[A]` and `[INIT]` must be declared in [`CIRCUITS_DECLARATION`](https://github.com/QuCF/QuCF/wiki/Section-CIRCUITS_DECLARATION) and described in [`CIRCUIT_STRUCTURE`](https://github.com/QuCF/QuCF/wiki/Section-CIRCUIT_STRUCTURE).
- The pattern `[reg-y]` specifies the qubits where information about $\phi_A$ will be saved.
    - Each bitstring of the qubits specified by the pattern`[reg-y]` encodes an integer `y`. 
    - The bitstring with the highest amplitude encodes `y` related to $\phi_A$.
- Once, the integer `y` is measured, the eigenphase $\phi_A$ can be computed in the following way</br>
$\phi_A = y2\pi/2^{n_y}$</br>
where $n_y$ is the number of qubits in `[reg_y]`.

- An example of estimating eigenphases of unitary operators are given [here](https://github.com/QuCF/QuCF/wiki/Example:-phase-estimation). 
- Remark: this technique can be used for estimating $\phi_A$ of only unitary matrices.
- To estimate eigenvalues $\lambda_H$ of a Hermitian matrix $H$, one can compute the eigenphases of the QSP Hamiltonian simulation of $H$. 
- This technique can be used for amplitude estimation as demonstrated, for instance, in Appendix B.2 in [this paper](https://arxiv.org/pdf/2212.09113#page=17).