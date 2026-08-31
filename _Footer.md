Simple example of use:

```python
from qiskit import QuantumCircuit
from Simulate import simulate

full_circuit_path="./Benchmarks/MQTbench/qft_indep/qftentangled_indep_qiskit_10.qasm"

circuit = QuantumCircuit.from_qasm_file(full_circuit_path)

tdd = simulate(cir=circuit, is_input_closed=True, is_output_closed=False, backend="FTDD")

print(tdd.to_array())
```