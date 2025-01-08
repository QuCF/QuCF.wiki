Gates and subcircuits within a circuit can be controlled by the states of other qubits, referred to here as **control nodes** or **control qubits**. 

## Control by unit or zero states
To specify control nodes, use the keywords `control` and `ocontrol`:
- `control` indicates the controlled operator (gate or subcircuit) takes action if the control qubits are in the unit state;
- `ocontrol` indicates the dependence on the zero state of the control qubit. 

```
gate X  v 2     control 2 v 1 s 2                           end_gate
gate Z  v 2     control v 1       ocontrol s 3              end_gate
gate Rz v 1 0.4 control v 6       ocontrol s 3 ocontrol s 4 end_gate
gate H  v 3     control s 3                                 end_gate
```
In the above example:
- the gate `X` inverts the qubit `v[1]` if `v[0] = 1` and `s[1] = 1`;
- the gate `Z` acts on the qubit `v[1]` if `v[0] = 1` and `s[0,1] = 0`;
- the gate `Rz(0.4)` acts on `v[0]` if `v[1,2] = 1`, `s[0,1]=0`, and `s[2]=0`;
- one Hadamard gate acts on `v[0]` and another acts on `v[1]` if `s[0,1]=1`.


## Filling control nodes
Filling control nodes are indicated by the keywords `control_e` and `ocontrol_e`.

`control_e [rp]` means that one sets 
- the dependence on the unit states of the qubits corresponding to the bits `1` in the bitstring represented by the [register pattern](https://github.com/QuCF/QuCF/wiki/Register-pattern) `[rp]`,
- and the dependence on the zero states of the qubits corresponding to the bits `0` in the same bitstring.

`ocontrol_e [rp]` is opposite to `control_e [rp]`.

EXAMPLE: let's assume that 
- the register `rx` has `1` qubit, 
- the register `ry` has `3` qubits,
- and the register `rz` has `4` qubits. 
```
gate H rx[0]  control_e ry[0]           end_gate
gate X rx[0] ocontrol_e 2 ry[1] rz[-1]  end_gate
gate Y rx[0]  control_e rz 6            end_gate
``` 
- `H` takes action if `ry` is in the state `|001>`,
- `X` takes action if `|101>_ry` and `|0111>_rz` (`[-1]` refers to the most significant qubit which is the leftmost in the bitstring),
- `Y` takes action if `|0110>_rz`.


## Group of gates controlled by the same control qubits (with-do)
If several gates are controlled by the same control qubits, one can organize the gates in a group controlled by the required qubits.
This allows one to avoid repeating the same control keywords for each gate.
Such a group starts from the expression `with [rp] do` and ends with the keyword `end_with`:
```
    with [rp]
    ...
    end_with
```
where the [register pattern](https://github.com/QuCF/QuCF/wiki/Register-pattern) `[rp]` indicates the qubits controlling each gate in the group.
One can have several nested controlled groups.
<!-- (However, after the `with`-keyword, one cannot indicate iterative control nodes.) -->

EXAMPLE: let's assume that the register `c` has `2` qubits.
```
with control_e c 1 do
    gate Y t[0] end_gate
    gate H t[0] control cc[0] end_gate

    with control cc[1] end_gate
        gate X t[0] ocontrol cc[2] end_gate
    end_with 
end_with
```
- `Y` acts if `c[0] = 1` and `c[1] = 0`,
- `H` acts if `c[0] = 1`, `c[1] = 0`, and `cc[0] = 1`,
- `X` acts if `c[0] = 1`, `c[1] = 0`, `cc[1] = 1`, and `cc[2] = 0`.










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









