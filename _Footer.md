Simple example of use:

```python
from qiskit import QuantumCircuit
from Simulate import simulate

full_circuit_path="./Benchmarks/MQTbench/qft_indep/qftentangled_indep_qiskit_10.qasm"

circuit = QuantumCircuit.from_qasm_file(full_circuit_path)

tdd = simulate(cir=circuit, is_input_closed=True, is_output_closed=False, backend="FTDD")

print(tdd.to_array())
```

This code should return the following result:


```bash
Using index order default:
 ->Circuit circuit-85 # Simulating circuit
Time: 0.004908561706542969
Other metrics: 
node: 586 / 5735 / 0.10218
add: 0 / 2639 / 0 / 1695
cont: 45 / 1106 / 0.0406872 / 1684
Final number of nodes: 5149, Number of garbage collection runs: 0
Max length buckets: 9 / Mean nodes x bucket: 1.25739 / Mean nodes x used bucket: 2.74029

{'gc': 0, 'add_hits': 0, 'cont_hits': 45, 'add_calls': 2639, 'cont_calls': 1106, 'unique_hits': 586, 'unique_calls': 5735, 'n_nodes_final': 5149, 'add_hit_ratio': 0.0, 'add_collisions': 1695, 'cont_hit_ratio': 0.0406872, 'nodes_x_bucket': 1.25739, 'cont_collisions': 1684, 'unique_hit_ratio': 0.10218, 'nodes_x_used_bucket': 2.74029, 'max_length_in_bucket': 9}
Other data:
{'memory_no_init': 7101732.0, 'memory_after': 7101732.0, 'memory_before': 7102772.0}
node: 586 / 5735 / 0.10218
add: 0 / 2639 / 0 / 1695
cont: 45 / 1106 / 0.0406872 / 1684
Final number of nodes: 5149, Number of garbage collection runs: 0
Max length buckets: 9 / Mean nodes x bucket: 1.25739 / Mean nodes x used bucket: 2.74029

Simulation done correctly
[4.41941738e-02+0.j         0.00000000e+00+0.j
 2.20970869e-02-0.02209709j ... 2.19615017e-02+0.02209667j
 4.15971416e-07-0.00013559j 4.41937579e-02+0.00013559j]
```