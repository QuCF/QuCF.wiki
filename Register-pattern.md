The qubits which should be addressed by a gate within a register in an `.oracle` file are described using the so-called `register pattern`.
A typical `register pattern` is
```
[n-regs] [name-reg-1] [qubit-loc-1] [name-reg-2] [qubit-loc-2]...
```
where `[n-regs]` is the number of registers to address, `[name-reg-j]` is name of the `j`-th register, 
and `[qubit-loc-j]` is the location of qubits to address in the `j`-th register.
The qubits in the entire pattern are sorted from the least to the most significant.
The locations `[qubit-loc-j]` can be described using either an integer, or an array of integers.

If one needs only a single register, one can omit the number of registers:
```
[name-reg] [qubit-loc]
``` 

## Using integers to indicate the location of qubits
In this case, `[qubit-loc-j]` is some integer `int`.
`QuCF` converts `int` into a bitstring (an array of bits).
The bits equal to `1` indicate qubits which should be addressed.

For instance, let's assume that our circuit has two registers, `v` and `s`, with `3` and `4` qubits, correspondingly.
Then, the following pattern
```
2 v 4 s 10
```
means that one addresses to
* the most-significant qubit in the register `v`, because the integer `4` has the bitstring `100`.
* the second and fourth qubits in the register `s`, because the integer `10` has the bitstring `1010`.

One can also have a negative integer, `-k`, which corresponds to the positive integer `2^n - k`, where `^` is the exponentiation operator, and `n` is the number of qubits in a considered register.
For instance, `s -1` corresponds to `s 15`, and `v -2` corresponds to `v 6`.

## Using an array of integers to indicate the location of qubits
In this case, `[qubit-loc-j]` is represented by an array of integers.
Each integer indicates a qubit index within a register. 
Each array is indicated by square brackets where indices are separated by blank space.
A qubit with the index `0` is the `least significant qubit` in the register.

The index `-k` corresponds to the positive integer `2^n - k`, where `^` is the exponentiation operator, and `n` is the number of qubits in a considered register.
For example, `-1` corresponds to the `most significant qubit` in the register.  

For instance, let's assume that our circuit has two registers, `v` and `s`, with `3` and `4` qubits, correspondingly.
Then, the following pattern
```
2 v [0 -1] s [1 3]
```
means that one addresses to
* the least-significant (the first) and most-significant (the third) qubits in the register `v`
* the second and fourth (the most significant) qubits in the register `s`
