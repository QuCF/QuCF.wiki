The section `MAIN_CIRCUIT` specifies the circuit to be emulated for various initial states.
- If several initial states are indicated, then `QuCF` calculates output states for each of these input states separately. 
- The `.oracle` file must have exactly one `MAIN_CIRCUIT` section.
- This section must appear after the section [`CIRCUITS_DECLARATION`](https://github.com/QuCF/QuCF/wiki/Section-CIRCUITS_DECLARATION).

Let's consider the circuit `U` [declared](https://github.com/QuCF/QuCF/wiki/Section-CIRCUITS_DECLARATION) previously.
One can consider the following example:
```
MAIN_CIRCUIT
   U                      // the circuit `U` is to be emulated.
   INPUT_STATE 2 x 1 y 7  // First initial condition: set the register `x` to `|01>` and `y` to `|0111>`.
   INPUT_STATE y 14       // Next initial condition: set the register `y` to `|1110>`.
   INPUT_STATE 0          // Next initial condition: the zero state, i.e. set `x` to `|00>` and `y` to `|0000>`.

   compute_prob 1   [focus_qubits]
   output_zero_state_of  [qubits_zero]
END_MAIN_CIRCUIT
```
Keyword `compute_prob`:
- If the keyword `compute_prob` is present and is followed by `1`, then the [outcome probabilities](https://quest-kit.github.io/QuEST/group__calc.html#gad0cc08d52cad5062553d6f78126780cc) of all possible states on the qubits `[focus_qubits]` are computed.
- The description of the qubits in `[focus_qubits]` follows the [register pattern](https://github.com/QuCF/QuCF/wiki/Register-pattern). 

Keyword `output_zero_state_of`:
- If the keyword `output_zero_state_of` is present, then `QuCF` returns the amplitudes of all states entangled with the zero states of the qubits `[qubits_zero]`.

The oracle can also read the initial state from the `[oracle-name]_INIT_STATE.hdf5` file if the keyword `INIT_FILE` is written:
```
MAIN_CIRCUIT
   INIT_FILE   
END_MAIN_CIRCUIT
```