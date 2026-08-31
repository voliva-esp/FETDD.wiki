When using the **simulate** function, a set of metrics would be calculated to evaluate the performance of the simulation tool and the internal data structures. Depending of the handler chosen, these metrics would be stored in a .csv file (file, hybrid) or shown in the terminal (print, hybrid). The calculated metrics can be divided in three categories

## Simulation Metrics

- **contraction_method** (string): The sorted name of the contraction method employed for the simulation.

- **n_qubits** (int): Number of qubits of the circuit simulated. 

- **time** (float): Amount of time employed during the contraction process. WARNING: It only includes the time of the contraction, and not the initialization, the time employed calculating the contraction path or the metrics, the preprocessing and the process of the results (if needed). 

- **gc** (int): Number of times the garbage collector was called during the contraction process. 

- **n_nodes_final** (int): Number of total nodes created by the end of the contraction process. As it counts both live and dead nodes and no node can be deleted, this value is also the maximum amount of nodes employed during the contraction process.

## Table metrics

- **max_length_in_bucket** (int): Maximum amount of nodes that are present in on bucket. The bigger this number, the slower the operations of the unique table would be. Any number bigger than 100 would mean most of the time of the contraction is employed in the lookups of the unique table.

- **nodes_x_bucket** (float): Ratio of how many nodes are in every bucket in average.

- **nodes_x_used_bucket** (float): Ratio of how many nodes are in every bucket that has at least one node in average. If this number is radically different than **nodes_x_bucket**, it means that the nodes are not getting spread along the unique table, so the hash function has poor quality for the simulation done.

- **unique_hits** (int): Relative to the unique table. Number of times a lookup was made and it found was it looked for.

- **unique_calls** (int): Relative to the unique table. Number of times a lookup was made.

- **unique_hit_ratio** (float): Relative to the unique table. Ratio between the hits and the calls (hits / calls).

- **add_hits**: Relative to the compute-add table. Number of times a lookup was made and it found was it looked for.

- **add_calls**: Relative to the compute-add table. Number of times a lookup was made.

- **add_hit_ratio**: Relative to the compute-add table. Ratio between the hits and the calls (hits / calls).

- **add_collisions**: Relative to the compute-add table. Number of times an operation tried to be stored in a bucket that was not empty (had another operation already). Depending on the collision policy, that is not necessarily equal to the number of operations overwritten (it is if the default policy is used).

- **cont_hits**: Relative to the compute-contraction table. Number of times a lookup was made and it found was it looked for.

- **cont_calls**: Relative to the compute-contraction table. Number of times a lookup was made.

- **cont_hit_ratio**: Relative to the compute-contraction table. Ratio between the hits and the calls (hits / calls).

- **cont_collisions**: Relative to the compute-contraction table. Number of times an operation tried to be stored in a bucket that was not empty (had another operation already). Depending on the collision policy, that is not necessarily equal to the number of operations overwritten (it is if the default policy is used).

## Memory metrics

- **memory_no_init**: Amount of RAM memory that the system is using before all structures (unique, compute-add and compute-contraction tables) are initialized. It should measure the RAM memory of all the PC, so be careful of doing other things while trying to simulate a circuit, as the memory might not be well-measured.

- **memory_after**: Amount of RAM memory that the system is using after the initialization and before the contraction process begin. It should measure the RAM memory of all the PC, so be careful of doing other things while trying to simulate a circuit, as the memory might not be well-measured.

- **memory_before**: Amount of RAM memory that the system is using after all the contraction process is done and just before the result ftdd is returned. It should measure the RAM memory of all the PC, so be careful of doing other things while trying to simulate a circuit, as the memory might not be well-measured.