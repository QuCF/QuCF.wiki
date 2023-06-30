Gates and subcircuits within a circuit can be controlled by other qubits called control nodes or control qubits.

## Control by unit or zero states
A standard way to specify condition nodes of a gate (or subcircuit) is to use the keywords `control` and `ocontrol`.
The first one indicates the conditioning on a unit state of control qubit, while the latter indicates the conditioning on a qubit `= 0`. 

```
gate X  v 2     control 2 v 1 s 2                           end_gate
gate Z  v 2     control v 1       ocontrol s 3              end_gate
gate Rz v 1 0.4 control v 6       ocontrol s 3 ocontrol s 4 end_gate
gate H  v 3     control s 3                                 end_gate
```

In the above example:
- the gate `X` inverts the qubit `v[1]` if `v[0] = 1` and `s[1] = 1`.
- the gate `Z` acts on the qubit `v[1]` if `v[0] = 1` and `s[0] = s[1] = 0`.
- the gate `Rz(0.4)` acts on `v[0]` if `v[1] = v[2] = 1`, `s[0,1]=0`, `s[2]=0`.
- one Hadamard gate on `v[0]` and one on `v[1]`, and each of these Hadamard gates is controlled by **both** `s[0]=1` and `s[1]=1`.


## Filling control nodes
Filling control nodes set dependence on the indicated state in the specified qubits within the specified registers, and set dependence on the opposite state in other qubits within the specified registers.

Example: assume that the register `rx` has `1` qubit, the register `ry` has `3` qubits, and the register `rz` has `4` qubits. Then,
```
gate H rx[0] control_e ry[0]                  end_gate
gate X rx[0] ocontrol_e 2 ry[1] rz[-1]        end_gate
gate Y rx[0] control_e rz 6                   end_gate
``` 
- the gate `H` is controlled by the unit state of the first qubit of the register `ry` and by the zero states of the second and third qubits of the same register.
- the `X` gate is controlled by the zero states of the qubit `ry[1]` and of the last qubit of the register `rz`.
Also, the same gate is controlled by the unit states of the first and third qubits of `ry`, and by the unit states of the first, the second and the third qubits of `rz`.
- the `Y` gate is controlled by the unit states of `rz[1]` and `rz[2]`, and by the zero states of `rz[0]` and `rz[3]`.


## Controlled block (with-block)
If several gates are controlled by the same control qubits, one can put the gates in a controlled block to avoid repeating the same control nodes for each gate.
Controlled block starts with the keyword `with` followed by the control nodes written as explained in previous sections.
(However, after the `with`-keyword, one cannot indicate iterative control nodes.)
After the keyword `do` one indicates all gates within the block.
Controlled block ends with the keyword `end_with`.
One can have several nested controlled blocks.

For example (assume that the considered circuit has three registers: `cc` with 3 qubits, `c` with 2 qubits, and `t` with 1 qubit):
```
with control_e c 1 do
   gate H t[0] control cc[0] end_gate
   with control cc[1] end_gate
      gate X t[0] ocontrol cc[2] end_gate
   end_with 
   gate Y t[0] end_gate
end_with
gate Z t[0] end_gate
```
Here, the Hadamard gate acts if `c[0] = 1`, `c[1] = 0`, and `cc[0] = 1`.
The `X` gate acts if `c[0] = 1`, `c[1] = 0`, `cc[1] = 1`, and `cc[2] = 0`.
The `Y` gate acts if `c[0] = 1`, `c[1] = 0`.
The `Z` gate does not have any control nodes.






<!--- ## Iterative control nodes
For standard single-target gates such as `X`, `H` or `Ry` (but not `swap` or `adder1`), one can indicate iterative control nodes by using keywords `control_it` and `ocontrol_it`.

```
gate X  v 3  control_it s 3               end_gate
gate H  v 6  control_it s 3 ocontrol s 12 end_gate
```

In the example above:
- one has one `X` gate on `v[0]` and one `X` gate on `v[1]`; 
  - the first `X` gate is controlled by `s[0]=1`;
  - the second `X` gate is controlled by `s[1]=1`;
- two Hadamard gates: one on `v[1]` and one on `v[2]`:
  - `H(v[0])` is controlled by `s[0]=1`, `s[2]=0`, and `s[3]=0`;
  - `H(v[1])` is controlled by `s[1]=1`, `s[2]=0`, and `s[3]=0`. --->












