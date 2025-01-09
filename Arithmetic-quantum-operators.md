## Incrementor and Decrementor

```
gate incrementor [target_qubits] end_gate
gate decrementor [target_qubits] end_gate
```
The operator increments/decrements the integer encoded in the qubits `[target_qubits]`.

EXAMPLE: 
```
MAIN_CIRCUIT  U                      
   INPUT_STATE x 3          
END_MAIN_CIRCUIT

CIRCUIT_STRUCTURE U
   gate incrementor x -1 end_gate  // 3 -> 4
END_CIRCUIT_STRUCTURE
```

- Synonyms: `adder1`/`subtractor1`.
- Similarly, one can use `adder2` and `adder3` (or `subtractor2` and `subtractor3`) to add (subtract) `2` and `3`, correspondingly. 


## Adder of a fixed unsigned integer
```
gate AdderFixed [target_qubits] <predefined_uint> [carry_qubit] end_gate
```
The operator adds the unsigned integer `<predefined_uint>` to the unsigned integer encoded in the qubits `[target_qubits]`. 
- The gate writes the result back to `[target_qubits]` and to the carry qubit `[carry_qubit]`.
- This is a slightly modified version of the adder presented in [Suau-21](https://dl.acm.org/doi/10.1145/3430030).

<!-- ## Subtractor of a fixed unsigned integer
```
gate SubtractorFixed [target_qubits] <predefined_uint> [sign_qubit] end_gate
```
The operator subtracts the unsigned integer `<predefined_uint>` from the unsigned integer encoded in the qubits specified by `[target_qubits]`. 
- The gate writes the result back to `[target_qubits]`. 
- The qubit `[sign_qubit]` is flipped if the resulting difference is negative.
- The implementation of the gate is based on the `AdderFixed`. -->

## Comparison with a fixed unsigned integer
```
gate ComparatorFixed [target_qubits] <predefined_uint> [qus_comp] end_gate
```
- Here, the pattern `[qus_comp]` specifies two qubits, named `c[0]` and `c[1]` here.
- Assume that `c[0]` is initialized in the zero state.
- `c[0]` is used by `ComparatorFixed` for intermediate computations and it is left untouched by the operator.
- The comparator inverts `c[1]` if the unsigned integer `<predefined_uint>` is strictly larger than the unsigned integer `uint_targ` encoded in the qubits specified by `[target_qubits]`. 
- Hence, `c[1]` is flipped when `uint_targ < predefined_uint`.
- The qubits `[target_qubits]` are left untouched by the operator.

The implementation of the gate is based on [Suau-21](https://dl.acm.org/doi/10.1145/3430030).

EXAMPLE:
```
CIRCUITS_DECLARATION 
   U  2 c 2 1 x 4 0
END_CIRCUITS_DECLARATION

MAIN_CIRCUIT  U                      
   INPUT_STATE x 3          
END_MAIN_CIRCUIT

CIRCUIT_STRUCTURE U
   gate ComparatorFixed x -1  4  c -1  end_gate  // the bit c[1] will be flipped 
   gate ComparatorFixed x -1  2  c -1  end_gate  // the bit c[1] will be left untouched 
END_CIRCUIT_STRUCTURE
```

## Adder
```
gate adder [target_qubits_v1] [target_qubits_v2] [target_qubits_c]  end_gate
```
The operator computes the sum `v1 + v2` where
- the unsigned integer `v1` is encoded in the qubits specified by the pattern `[target_qubits_v1]`; 
- the unsigned integer `v2` is encoded in the qubits specified by the pattern `[target_qubits_v2]`; 
- the sum `v1 + v2` is written to the qubits `[target_qubits_c[0], target_qubits_v2[:]]`;
- the qubit `target_qubits_c[0]` stores the most-significant bit (carry bit) of the sum;
- the patterns `[target_qubits_v1]`, `[target_qubits_v2]`, and `[target_qubits_c]` must specify the same number of qubits.

<!-- ## Subtractor
```
gate subtractor [target_qubits_v1] [target_qubits_v2] [target_qubits_c] end_gate
```
The operator computes the difference `v2 - v1` where 
- the unsigned integers `v1` and `v2` are encoded in the qubits specified by the patterns `[target_qubits_v1]` and `[target_qubits_v2]`, respectively;
- the result is written to the qubits `[target_qubits_c[0], target_qubits_v2[:]]`;
- if the difference is negative, then the operator inverts `target_qubits_c[0]`, i.e. the least-significant qubit in the pattern `[target_qubits_c]`;
- the patterns `[target_qubits_v1]`, `[target_qubits_v2]`, and `[target_qubits_c]` must specify the same number of qubits. -->


## Adder by using QFT
```
gate adder_qft [qs_v1] [qs_v2] [q_carry] end_gate
```
The operator adds the unsigned integer stored in the qubits `[qs_v2]` to the unsigned integer encoded in the qubits `[qs_v1]`. 
- The result is written back to the qubits `[qs_v1]` and the carry qubit `[q_carry]`.

<!-- ## Subtractor by using QFT
```
gate subtractor_qft [qs_v1] [qs_v2] [q_sign] end_gate
```
The operator computes `v1 - v2` where
- the unsigned integer `v1` is encoded in the qubits `[qs_v1]`;
- the unsigned integer `v2` is encoded in the qubits `[qs_v2]`;
- the result is written back to the qubits `[qs_v1]` and the sign qubit `[q_sign]`;
- the qubit `[q_sign]` is flipped if the resulting difference is negative. -->