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
- The keyword [`control`/`ocontrol`](https://github.com/QuCF/QuCF/wiki/Control-nodes) indicates that 
the unit/zero states of the qubits described in the register pattern `[regp for c-qubits]`/`[regp for 0-c-qubits]` control the action of the gate.

**Subcircuits**:
- The keywords `circuit` and `end_circuit` encapsulate the position of a subcircuit.
- The name `[subcircuit-name]` must correspond to one of the circuits declared in the section [`CIRCUITS_DECLARATION`](https://github.com/QuCF/QuCF/wiki/Section-CIRCUITS_DECLARATION).
- The register pattern `[subcircuit-position]` specifies the position of the subcircuit in the circuit `[circuit_name]`.
- Qubits of `[subcircuit-name]` are connected to qubits of `[circuit_name]` in ascending order, starting from the least-significant qubits.
- If `[subcircuit-position]` is `-1`, then the subcircuit qubits are connected to the least-significant qubits of the circuit `[circuit_name]`. 
- A simple example can be found [here](https://github.com/QuCF/QuCF/tree/main/tests/test_simple_circuit).

### Hermitian adjoint gates and subcircuits
If one wants to create a Hermitian adjoint (an inverse) gate or subcircuit, one should use the keywords `igate` and `icircuit`, correspondingly:<br>
`igate    ... end_gate`    <br>
`icircuit ... end_circuit` <br>

### Reading circuit structure from an external `.oracle` file
Circuit structure can be read from another `.oracle` file by using the keyword `file`, e.g.
```
CIRCUIT_STRUCTURE U
   gate H r[0] end_gate
   file [file_name]
END_CIRCUIT_STRUCTURE
```
where the file `[file_name].oracle` describes the rest of the circuit `U`, e.g.
```
   gate X r[0] end_gate
   gate Y r[1] end_gate
```
and **does not contain any other sections**.


### Example 1
Here, let's assume that the register `v` has four qubits.
```
CIRCUIT_STRUCTURE OF      
   gate X v 1  end_gate  
   gate Rz v 4 0.2 control v 1 end_gate   
END_CIRCUIT_STRUCTURE
```
- Pauli `X` gate is placed at the least-significant qubit of the register `v` (i.e. at `v[0]`).
- The rotation gate `Rz(0.2)` gate is placed at the third qubit (because `4 -> 0100`), i.e. at `v[2]`.
This gate is also  controlled by `v[0] = 1`.

### Example 2
Here, let's assume that the register `s` has four qubits.
```
CIRCUIT_STRUCTURE OH
   gate H  s 3                   end_gate   
   gate Ry s 1 2.4 ocontrol s 10 end_gate   
END_CIRCUIT_STRUCTURE
```
- One Hadamard gate is placed at `s[0]` and another Hadamard gate is placed at `s[1]`, because `3 -> 0011`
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
    - `2 s 9 v 3` corresponds to the bitstring `1001` in the register `s` of the circuit `U` and the bitstring `11` in the register `v` of the circuit `U`; 
    - these bitstrings describe the following sorted array of qubits: `[ v[1] v[0] s[3] s[0] ]`;
    - these qubits of `U` are connected to the qubits of `OH` in ascending order, where the rightmost qubit, i.e. `s[0]`, is connected to the least-significant qubit of `OH`;
    - hence, the first two qubits of `OH` are connected to the qubits `s[0]` and `s[3]` of `U`,
    - and the last two qubits of `OH` are connected to `v[0]` and `v[1]` of `U`.
- Hence<br>
`OH: s[0] -> U: s[0]`<br>
`OH: s[1] -> U: s[3]`<br>
`OH: s[2] -> U: v[0]`<br>
`OH: s[3] -> U: v[1]`