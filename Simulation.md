## Description of the _simulate_ function

```python
def simulate(cir, is_input_closed=True, is_output_closed=True, use_tetris=False, use_slicing=False,
             contraction_method='seq', n_indices=1, slicing_method="max", backend="PyTDD", handler_name="file")

```

* **cir**: Quantum circuit in the form of 'QuantumCircuit' class of qiskit.
* **is_input_closed**: True if you want to close the input.
* **is_output_closed**: True if you want to close the output.
* **use_tetris**: True if you want to apply the Tetris preprocessing. It will be apply after setting the corresponding tensors to perform the selected method of simulation, and before the slicing process.
* **use_slicing**: True if you want to apply slicing.
* **contraction_method**: Name of the contraction method you want to use to calculate the contraction path. Can be one of the following:
  * _Sequential_ (**seq**): Set by default. Contracts the tensors in the same order that are set in the input array.
  * _Cotengra_ (**cot**): Uses a predefined cotengra configuration for calculating the contraction path.
  * _K-Operations_ (**k-ops**): 
  * _Iterative pairing_ (**pair**):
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