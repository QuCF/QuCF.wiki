The location of qubits within registers in `.oracle` files is described using the so-called `register pattern`.

## Set target qubits by indicating an integer
`Register pattern` indicates the number of registers `[n-regs]` where the desired target qubits are placed, and for each register in the pattern, it indicates a register name (`[name-reg-1]`, `[name-reg-2]` etc.) and an integer (`[int-1]`, `[int-2]` etc.) that is converted into a bitstring:
```
[n-regs] [name-reg-1] [int-1] [name-reg-2] [int-2]...
```
The registers and qubits within the registers are sorted from least to more significant.

If one needs only a single register in a pattern, one can omit the number of registers:
```
[name-reg] [int]
```
For instance, assume that a circuit has two registers, `v` and `s`, with 3 and 4 qubits, correspondingly.
Then, the following pattern
```
2 v 4 s 10
```
means that one considers the bitstring `|100>` in the register `v`, and the bitstring `|1010>` in the register `s`.

One can also have a negative integer. If the register `s` has 4 qubits, then `s -1` means `(2^4 - 1) = 15` that corresponds to the bitstring `|1111>`.
Correspondingly, `s -2` means `(2^4 - 2)`, which is `|1110>`.

## Set target qubits by indicating an array of qubit indices
Here, `register pattern` indicates the number of target registers and the register names that should be considered, but now for each register the pattern indicates an array with qubit indices where the target qubits are placed. 
Each array is indicated by square brackets where indices are separated by blank space.
A qubit with the index zero is the `least significant qubit` in the register.

```
gate H 2 rx [0 1 3] ry[2] control rz[-1 -2] end_gate
```

Here, Hadamard gates are placed at the first (least significant, the very bottom qubit in a register in a cricuit), second and fourth qubits in the register `rx`, and at the third qubit in the register `ry`.
Moreover, each Hadamard gate is controlled by the unit states of the last (the most significant, the topmost qubit in a register in a circuit) and the second-to-last qubits in the register `rz`.
