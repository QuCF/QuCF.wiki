## Basic principles
- The description of a gate is encapsulated by the keywords `gate` and `end_gate` and must be within a section [CIRCUIT_STRUCTURE](https://github.com/QuCF/QuCF/wiki/Section-CIRCUIT_STRUCTURE).
- To create an inverse gate, use the keywords `igate` and `end_gate`.
- The type of each gate is indicated after the keyword `(i)gate`.
- All gates can be [controlled](https://github.com/QuCF/QuCF/wiki/Control-nodes) by other qubits,
    - the control qubits are always indicated at the end of the gate description.
- The target and control qubits of a gate are described using the [register patterns](https://github.com/QuCF/QuCF/wiki/Register-pattern).
```
(i)gate [gate_type] ... [(o)control] end_gate
```