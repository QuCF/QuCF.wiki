## Incrementor and Decrementor

```
gate incrementor [target_qubits] [control] end_gate
gate decrementor [target_qubits] [control] end_gate
```
Increment/decrement the integer encoded within the qubits `[target_qubits]` (which are expressed as the [register pattern](https://github.com/QuCF/QuCF/wiki/Register-pattern)): e.g., `|0101>` becomes `|0110>` or `|0101>` becomes `|0100>`.
Synonyms: `adder1`, `subtractor1`.
Similarly, one can use adder2, adder3 (or subtractor2, subtractor3) to add (subtract) 2 or 3. 


## Adder of a fixed unsigned integer
```
gate AdderFixed [target_qubits] <predefined_uint> [carry_qubit] end_gate
```
Add the unsigned integer `<predefined_uint>` to the unsigned integer encoded in the qubits `[target_qubits]`. The gate writes the result back to `[target_qubits]` and to the carry qubit `[carry_qubit]`.
This is a slightly modified version of the adder presented in Ref. [[7]](https://github.com/QuCF/QuCF/wiki/References).

## Subtractor of a fixed unsigned integer
```
gate SubtractorFixed [target_qubits] <predefined_uint> [sign_qubit] end_gate
```
Subtract `<predefined_uint>` from the unsigned integer encoded in `[target_qubits]`. The gate writes the result back to `[target_qubits]`. 
The qubit `[sign_qubit]` is inverted if the resulting difference is negative.
The implementation of the gate is based on the `AdderFixed` (see Ref. [[7]](https://github.com/QuCF/QuCF/wiki/References)).

## Comparison with a fixed unsigned integer
```
gate ComparatorFixed [target_qubits] <predefined_uint> [qus_comp] end_gate
```
The comparator inverts the most significant qubit in `[qus_comp]` if `<predefined_uint>` is strictly larger than the unsigned integer `uint_targ` encoded in `[target_qubits]`. 
In other words, `qus_comp[-1]` is flipped when `uint_targ < predefined_uint`.

The register `[qus_comp]` must consist of two qubits.
The qubits `[target_qubits]` and the less significant qubit in `[qus_comp]` (which is used for the computation within the gate) are left untouched.

The implementation of the gate is based on the `SubtractorFixed` (see Ref. [[7]](https://github.com/QuCF/QuCF/wiki/References)).

## Adder
```
gate adder [target_qubits_v1] [target_qubits_v2] [target_qubits_c] [control] end_gate
```
Add the unsigned integer `v1` encoded within the register `target_qubits_v1` to the unsigned integer `v2` (which is encoded in `target_qubits_v2`).
The sum `v1 + v2` is written to the qubits `[target_qubits_c[0], target_qubits_v2[:]]`, where the qubit `target_qubits_c[0]` stores the most significant bit of the sum.<br>
The three target registers must be of the same size.<br>

## Subtractor
```
gate subtractor [target_qubits_v1] [target_qubits_v2] [target_qubits_c] [control] end_gate
```
The subtractor computes the difference `uint2 - uint1`, where the unsigned integers `uint1` and `uint2` are encoded into the bitstrings in the qubits `[target_qubits_v1]`, `[target_qubits_v2]`, respectively.
The result is written to the qubits `[target_qubits_c[0], target_qubits_v2[:]]`
The three registers: `[target_qubits_v1]`, `[target_qubits_v2]` and `[target_qubits_c]`, - must be of the same size.
If the difference is negative, then the gate inverts the least significant qubit in the register `[target_qubits_c]`.

## Adder by using QFT
```
gate adder_qft [qs_v1] [qs_v2] [q_carry] [control] end_gate
```
Add uint stored in the qubits `qs_v2` to the one stored in `qs_v1`. 
`q_carry` is the carry qubit of the result. The result is written to the qubits `qs_v1` and the carry qubit `q_carry`.

## Subtractor by using QFT
```
gate subtractor_qft [qs_v1] [qs_v2] [q_sign] [control] end_gate
```
Subtract uint stored in the qubits `qs_v2` from the one stored in `qs_v1`: `v1` - `v2`.
The qubit `q_sign` is inverted if the resulting difference is negative.
The result is written to the qubits `qs_v1` and the sign qubit `q_sign`.