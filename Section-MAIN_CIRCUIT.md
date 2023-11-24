The section `MAIN_CIRCUIT` indicates the circuit whose quantum state will be computed to compute for each indicated initial state.
If several initial states are indicated, then `QuCF` will calculate output states for each of these input states. 
The `.oracle` file must have only one `MAIN_CIRCUIT` section.
Taking into account the [previously declared circuit](https://github.com/QuCF/QuCF/wiki/Section-CIRCUITS_DECLARATION) `U`, one can consider the following example:

```
MAIN_CIRCUIT
   U                      // the circuit `U` is to be emulated.
   INPUT_STATE 2 v 1 s 7  // Set the register `v` to `|01>`, and `s` to `|0111>`.
   INPUT_STATE s 14       // Set the register `s` to `|1110>`.
   INPUT_STATE 0        // Zero state: set `v` to `|00>`, and `s` to `|0000>`.

   compute_prob 1   [focus_qubits]
   output_zero_state_of  [qubits_zero]
END_MAIN_CIRCUIT
```
If the keyword `compute_prob` is present and is followed by `1`, then the [outcome probabilities](https://quest-kit.github.io/QuEST/group__calc.html#gad0cc08d52cad5062553d6f78126780cc) of all possible states on the qubits `[focus_qubits]` are computed.
The description of the qubits in `[focus_qubits]` follows the [register pattern](https://github.com/QuCF/QuCF/wiki/Register-pattern). 

If the keyword `output_zero_state_of` is present, then output (in the `_OUTPUT.hdf5` file) amplitudes of all states entangled with the zero states of the qubits `qubits_zero`.

The oracle can also read the initial state from the `[oracle-name]_INIT_STATE.hdf5` file if the keyword `INIT_FILE` is written:

```
MAIN_CIRCUIT
   INIT_FILE   
END_MAIN_CIRCUIT
```