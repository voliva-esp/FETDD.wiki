## > _simulate_ <

```python
def simulate(cir, is_input_closed=True, is_output_closed=True, use_tetris=False, use_slicing=False,
             contraction_method='seq', n_indices=1, slicing_method="max", backend="PyTDD", 
             handler_name="file", index_order_method="default")

```

Basic function for using the tool. This encapsulates all the workflow for performing a simulation. It is really encouraged to using it, as changes in the workflow can lead to high differences in the performance of the tool.

### Parameters

* **cir**: Quantum circuit in the form of 'QuantumCircuit' class of qiskit.


* **is_input_closed**: True if you want to close the input.


* **is_output_closed**: True if you want to close the output.


* **use_tetris**: True if you want to apply the Tetris preprocessing. It will be apply after setting the corresponding tensors to perform the selected method of simulation, and before the slicing process.


* **use_slicing**: True if you want to apply slicing.


* **contraction_method**: Name of the contraction method you want to use to calculate the contraction path. Can be one of the following:

  * _Sequential_ (**seq**): Set by default. Contracts the tensors in the same order that are set in the input array.

  * _Cotengra_ (**cot**): Uses a predefined cotengra configuration for calculating the contraction path.

  * _Iterative pairing_ (**pair**): In the same order that are set in the input array, contracts iteratively pairs of tensor from left to right. For example, given the array [T<sub>1</sub>, T<sub>2</sub>, T<sub>3</sub>, T<sub>4</sub>], the contraction order will be T<sub>1-2</sub> = (T<sub>1</sub>, T<sub>2</sub>), T<sub>3-4</sub> = (T<sub>3</sub>, T<sub>4</sub>), T<sub>total</sub> = (T<sub>1-2</sub>, T<sub>3-4</sub>).

  * _K-Operations_ (**k-ops**): It divides the tensors in blocks of K tensor. Each block is first contracted using the **pair** method, and the result of each block is then contracted using the **seq** method.

  * _Smart iterative pairing_ (**spair**): Only for when slicing is used. Applies the iterative pairing algorithm but avoids the tensors that had an index involve in the slicing process.


* **n_indices**: Only for when slicing is used. Number of indices to slice. 1 by default.


* **slicing_method**: Only for when slicing is used. Algorithm use to select the indices to slice. Can be one of the following:

  * _Maximal slicing_ (**max**): Set by default. Counts for each index the number of tensors in which appears and select to slice the indices with the maximum amount of tensors involved. In case of a tie, the selected indices are selected at random between them.

  * _Cotengra_ (**cot**): Uses a predefined cotengra configuration to calculate the indices to slice.


* **backend**: Tool to use to make the simulations. Can be one of the following:

  * _PyTDD_: Set by default. Original TDD version written in python. Uses Tensor networks as well as Decision Diagrams.

  * _FTDD_: Adapted version of the PyTDD written in C++. Uses Tensor networks as well as Decision Diagrams.

  * _GTN_: Google Tensor Network.


* **handler_name**: Output handler to use when printing the results of the simulation process. Can be one of the following:

  * _file_: Set by default. Writes the output into a file.

  * _print_: Writes the output in the terminal.

  * _hybrid_: Combines the _file_ and _print_ options.


* **index_order_method**: Name of the global index order using that will determine how the levels of the TDD will be arranged. Can be:
  * Alphanumeric (**default**): The original implementation that uses a single static index-ordering method. After converting the quantum circuit into a Tensor Network, the tool assigns a name to each tensor index and orders the indices according to these names. Therefore, the resulting order depends directly on the naming convention used during the circuit-to-tensor-network conversion. For the default naming convention, it means that the order is first the input indices in an alphanumeric order, then the in-between indices from left to rigth and from up to down, and finally all the output indices.

  * Reverse Cuthill-McKee (**rcm**): Classical graph-theoretic heuristic originally conceived for bandwidth reduction in sparse symmetric matrices. It aims to localize dependencies by minimizing the distance between related indices (that means, indices that in any given moment are used at the same time in any TDD of the contraction process) within the diagram's hierarchy.

  * Path-based Ordering (**path**): Static strategy that leverages the specific sequence of operations planned for the simulation (contraction path). It minimizes the distance in the index order of the indices involved in each contraction during the simulation process.

### Example of use

```python
from qiskit import QuantumCircuit
from Simulate import simulate

full_circuit_path="./Benchmarks/MQTbench/qft_indep/qftentangled_indep_qiskit_10.qasm"

circuit = QuantumCircuit.from_qasm_file(full_circuit_path)

tdd = simulate(cir=circuit, is_input_closed=True, is_output_closed=False, backend="FTDD")

print(tdd.to_array())
```

## > _contract_with_FTDD_ <

```python
def contract_with_FTDD(path, tns, indices, n, N=12)
```

### Parameters

* **path**: Array that contains the contraction path to use for the contraction.

* **tns**: List of all Tensor Networks to contract (1 if no slicing had been applied).

* **indices**: List of all indices of the Tensor Networks.

* **n**: Number of qubits of the TN.

* **N**: Determines the number of buckets to use (2^N).

### Example of use

This example is a simplification of the workflow. If you really want to do it this way, please study the _simulate_ function in detail. If unsure, please use the _simulate_ function to avoid any mistake.

```python
from source.Simulate import SlicedTensorNetwork, calculate_path, contract_with_FTDD
from source.TDD_Q import cir_2_tn_lbl, get_real_qubit_num, add_inputs
from source.IndexOrder import calculate_order
from qiskit import QuantumCircuit


# Params of the simulation
full_circuit_path="./Benchmarks/MQTbench/qft_indep/qftentangled_indep_qiskit_10.qasm"
index_order_method = 'default'
contraction_method = 'seq'
tensors_to_slice = []

# Preparing the quantum circuit
circuit = QuantumCircuit.from_qasm_file(full_circuit_path)

tn, all_indices_lbl, depth = cir_2_tn_lbl(circuit)
n = get_real_qubit_num(circuit)

state = [0] * n
add_inputs(tn, state, n)
tns = [SlicedTensorNetwork(tn, [], [])]  # Only 1 to not apply slicing

# Calculating the orders
path = calculate_path(tns[0], contraction_method, tensors_to_slice=tensors_to_slice)
index_order = calculate_order(index_order_method, tns[0].generate_tn().tensors, path, default=all_indices_lbl)

# Simulate
tdd = contract_with_FTDD(path, tns, index_order, n)

# Results
print(tdd.to_array())
```