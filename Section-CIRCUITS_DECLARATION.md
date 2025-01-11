This section declares circuit names and circuit registers:
```
CIRCUITS_DECLARATION
   [circuit_name_1] [n-registers] [name-of-reg-1] [n-qubits-in-reg-1] [flag-ancilla] [name-of-reg-2] [n-qubits-in-reg-2] [flag-ancilla] ...
   [circuit_name_2] [n-registers] [name-of-reg-1] [n-qubits-in-reg-1] [flag-ancilla] [name-of-reg-2] [n-qubits-in-reg-2] [flag-ancilla] ...
   ...
END_CIRCUITS_DECLARATION
```
- The `.oracle` file must contain exactly one `CIRCUITS_DECLARATION` section.
- This section must appear before the section [`MAIN_CIRCUIT`](https://github.com/QuCF/QuCF/wiki/Section-MAIN_CIRCUIT).
- The unsigned integer `[n-registers]` indicates the total number of registers in a considered circuit.
- One can omit `[n-registers]`, if it is equal to `1`.
- If `[flag-ancilla] = 0`, then the corresponding register contains non-ancillary qubits (also called state qubits).
- If `[flag-ancilla] = 1`, then the corresponding register contains ancillary qubits.
- The leftmost register is the most significant and it is placed at the top of the circuit.
- The registers containing state qubits must be positioned on the rightmost side. i.e. these registers should be the least-significant.

Example:
```
CIRCUITS_DECLARATION 
   OF v 3 0         // the circuit OF has a single register with the name v, the register has 3 qubits.
   OH s 4 0         // the circuit OH has a single register with the name s, the register has 4 qubits.
   U 2 x 2 1 y 4 0  // the circuit U has 2 registers: the register x with 2 ancillary qubits and the register y with 4 state qubits.
END_CIRCUITS_DECLARATION
```