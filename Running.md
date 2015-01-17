Faster wraps OpenMPI interfaces. THe easyest way to run it is to use MPI's runtime commands.

Example (inside faster's build directory):

```bash
mpirun --hostfile hosts.txt ./example/fexample-int
```

Pagerank
--------

```bash
mpirun --hostfile hosts.txt ./example/pagerank ../res/graph1000.al
```
