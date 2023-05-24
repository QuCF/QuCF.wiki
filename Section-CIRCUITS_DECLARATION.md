This section indicates circuit names and circuit registers:

```
[circuit_name_1] [n-registers] [reg-1] [n-qubits-in-reg-1] [flag-ancilla] [reg-2] [n-qubits-in-reg-2] [flag-ancilla] ...
[circuit_name_2] [n-registers] [reg-1] [n-qubits-in-reg-1] [flag-ancilla] [reg-2] [n-qubits-in-reg-2] [flag-ancilla] ...
...
```

if `[flag-ancilla] = 1`, then the corresponding register is considered as an ancilla register.
The `.oracle` file must have only one `CIRCUITS_DECLARATION` section.

```
CIRCUITS_DECLARATION 
   OF v 3 0         // the circuit OF has a single register with the name v and 3 qubits.
   OH s 4 0         // the circuit OH has a single register with the name s and 4 qubits.
   U 2 v 2 1 s 4 0  // the circuit U has 2 registers: the register v (ancilla register) with 2 qubits and the register s with 4 qubits.
END_CIRCUITS_DECLARATION
```
Also, in the circuit `U`, the register 's' is the less significant than the register `v`.