The section `CIRCUIT_STRUCTURE` specifies the structure of a particular circuit.
- The circuit must have been declared before in the section [CIRCUITS_DECLARATION](https://github.com/QuCF/QuCF/wiki/Section-CIRCUITS_DECLARATION).
- The `.oracle` file must have exactly one `CIRCUIT_STRUCTURE` section for each declared circuit.

The general structure of the section is the following:
```
CIRCUIT_STRUCTURE [circuit_name]
   gate    [gate_name] [regp for t-qubits] [pars] control [regp for c-qubits] ocontrol [regp for 0-c-qubits] end_gate
   circuit [subcircuit-name] [subcircuit-position] end_circuit
   ...
END_CIRCUIT_STRUCTURE
```
Here, `[circuit_name]` is the name of the circuit to be described in this section.
- The name `[circuit_name]` must correspond to one of the circuits declared in the section [`CIRCUITS_DECLARATION`](https://github.com/QuCF/QuCF/wiki/Section-CIRCUITS_DECLARATION).

**Gates**:
- The keywords `gate` and `end_gate` encapsulate the description of a gate.
- `[regp for t-qubits]` is a [register pattern](https://github.com/QuCF/QuCF/wiki/Register-pattern) indicating the target qubit(s) of a gate.
- `[pars]` are the gate parameters, if necessary.
- The keyword [`control`/`ocontrol`](https://github.com/QuCF/QuCF/wiki/Control-nodes) indicates that the unit/zero state of the qubits described in the register pattern `[regp for c-qubits]`/`[regp for 0-c-qubits]` control the action of the gate.

**Subcircuits**:
- The keywords `circuit` and `end_circuit` encapsulate the position of a subcircuit.
- The name `[subcircuit-name]` must correspond to one of the circuits declared in the section [`CIRCUITS_DECLARATION`](https://github.com/QuCF/QuCF/wiki/Section-CIRCUITS_DECLARATION).
- The register pattern `[subcircuit-position]` specifies the position of the subcircuit in the circuit `[circuit_name]`.
- Qubits of `[subcircuit-name]` are connected to qubits of `[circuit_name]` in ascending order, starting from the least significant qubits.
- If `[subcircuit-position]` is `-1`, then the subcircuit qubits are connected to the qubits of the circuit `[circuit_name]` in ascending order, starting from the least significant qubit.
- A simple example can be found [here](https://github.com/QuCF/QuCF/tree/main/tests/test_simple_circuit).

### Hermitian adjoint gates and subcircuits
If one wants to create a Hermitian adjoint gate or subcircuit, one should use the keywords `igate` and `icircuit`, correspondingly:<br>
`igate    ... end_gate`    <br>
`icircuit ... end_circuit` <br>

### Reading circuit structure from an external `.oracle` file
Circuit structure can be read from another `.oracle` file by using the keyword `file` followed by the file name without `.oracle`.
For instance:
```
CIRCUIT_STRUCTURE U
   gate H r[0] end_gate
   file subcircuit_of_U
END_CIRCUIT_STRUCTURE
```
where, for example, the file `subcircuit_of_U.oracle` contains only two lines
```
gate X r[0] end_gate
gate Y r[1] end_gate
```
and **does not contain any other sections**.
Here, the circuit `U` reads gates from the file `subcircuit_of_U.oracle`. 
As a results, `U` consists of the Hadamard gate and the Pauli `X` and `Y` gates.


### Example 1
Here, let's assume that the register `v` has four qubits.
```
CIRCUIT_STRUCTURE OF      
   gate X v 1  end_gate  
   gate Rz v 4 0.2 control v 1 end_gate   
END_CIRCUIT_STRUCTURE
```
Here:
- Pauli `X` gate is placed at the least-significant qubit of the register `v` (i.e. at `v[0]`).
- The rotation gate `Rz(0.2)` gate is placed at the third qubit (because `4 -> 0100`), i.e. at `v[2]`.
This gate is also  controlled by `v[0] = 1`.

### Example 2
```
CIRCUIT_STRUCTURE OH
   gate H  s 3                   end_gate   
   gate Ry s 1 2.4 ocontrol s 10 end_gate   
END_CIRCUIT_STRUCTURE
```
Here:
- One Hadamard gate is placed at `s[0]` and one Hadamard gate is placed at `s[1]`.
- The gate `Ry(2.4)` at `s[0]` takes action only if `s[1] = 0` and `s[3] = 0`, as `10 -> 1010`.

### Example 3
```
CIRCUITS_DECLARATION
   OF v 3 0
   OH s 4 0
   U 2 v 2 1 s 4 0
END_CIRCUITS_DECLARATION

CIRCUIT_STRUCTURE U
   circuit OF -1            end_circuit
   circuit OH 2 s 9 v 3     end_circuit
END_CIRCUIT_STRUCTURE
```
- `circuit OF -1 end_circuit` means that the qubits `v[0]`, `v[1]`, and `v[2]` of the subcircuit `OF` are connected to the qubits `s[0]`,`s[1]`,and `s[2]` of the circuit `U`, correspondingly.
- `circuit OH 2 s 9 v 3 end_circuit`:
    - `2 s 9 v 3` describes the bitstring `|1001>` in the register `s` of the circuit `U` and the bitstring `|11>` in the register `v` of the circuit `U`. These bitstrings are converted into the array `[ v[1] v[0] s[3] s[0] ]`,
    - thus, the first two qubits of the subcircuit `OH` are connected to the qubits `s[0]` and `s[3]` of the circuit `U`, 
    - and the last two qubits of `OH` are connected to `v[0]` and `v[1]` of `U`.
- Hence<br>
`OH: s[0] -> U: s[0]`<br>
`OH: s[1] -> U: s[3]`<br>
`OH: s[2] -> U: v[0]`<br>
`OH: s[3] -> U: v[1]`