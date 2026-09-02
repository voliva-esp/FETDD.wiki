## Prepare the virtual machine

```python
pyenv global 3.8.20
python -m venv .venv
source ./.venv/bin/activate
pip install -r requirements.txt
```

## Check installation

From the working directory, and assuming the virtual machine is already activated, first thing is to launch the unitary test to check that all tools and packages installed within the library works well. This can be done by the commands:

```bash
export PYTHONPATH=.
python3 source/Test/testAll.py 
```

If no errors were detected, then the next step is to check the fidelity of the calculations. This can be done by executing the DemoFTDD.py

```bash
python3 TestFTDD/DemoFTDD.py
```

## Code example for simulating

To get starter, here is a simple example (that will be called example.py) of how to use tool to simulate a quantum circuit:

```python
from qiskit import QuantumCircuit
from Simulate import simulate

full_circuit_path="./Benchmarks/MQTbench/qft_indep/qftentangled_indep_qiskit_10.qasm"

circuit = QuantumCircuit.from_qasm_file(full_circuit_path)

tdd = simulate(cir=circuit, is_input_closed=True, is_output_closed=False, backend="FTDD")

print(tdd.to_array())
```

## Running the code

From the working directory, and assuming the virtual machine is already activated, we need to execute the following commands:

```bash
export PYTHONPATH=.
python3 example.py
```

And this code should return the following result:


```bash
Using index order default:
 ->Circuit circuit-85 # Simulating circuit
Time: 0.004880189895629883
Other metrics: 
node: 590 / 5739 / 0.102805
add: 0 / 2639 / 0 / 1688
cont: 49 / 1114 / 0.0439856 / 1677
Final number of nodes: 5149, Number of garbage collection runs: 0
Max length buckets: 11 / Mean nodes x bucket: 1.25739 / Mean nodes x used bucket: 2.78475

{'gc': 0, 'add_hits': 0, 'cont_hits': 49, 'add_calls': 2639, 'cont_calls': 1114, 'unique_hits': 590, 'unique_calls': 5739, 'n_nodes_final': 5149, 'add_hit_ratio': 0.0, 'add_collisions': 1688, 'cont_hit_ratio': 0.0439856, 'nodes_x_bucket': 1.25739, 'cont_collisions': 1677, 'unique_hit_ratio': 0.102805, 'nodes_x_used_bucket': 2.78475, 'max_length_in_bucket': 11}
Other data:
{'memory_no_init': 6355024.0, 'memory_after': 6356584.0, 'memory_before': 6355024.0}
node: 590 / 5739 / 0.102805
add: 0 / 2639 / 0 / 1688
cont: 49 / 1114 / 0.0439856 / 1677
Final number of nodes: 5149, Number of garbage collection runs: 0
Max length buckets: 11 / Mean nodes x bucket: 1.25739 / Mean nodes x used bucket: 2.78475

Simulation done correctly
[4.41941738e-02+0.j         0.00000000e+00+0.j
 2.20970869e-02-0.02209709j ... 2.19615017e-02+0.02209667j
 4.15971416e-07-0.00013559j 4.41937579e-02+0.00013559j]
```