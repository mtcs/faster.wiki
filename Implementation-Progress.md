Fast Distributed Dataset (FDD) types:
-----------------------------------------------

- Simple ( char, int, long int, float and double ).
- Pointer ( char \*, int \*, long int \*, float \* and double \* ) (__WILL BE DISCONTINUED IN THE FUTURE__).
- Containers ( std::vector<simple>, std::string ).
- Indexed FDDs - pair of Key (simple or string) and Data (simple, pointer or container).
- Grouped (a group of two or tree datasets).

Data Functions
-------------------

- Map - transform a data item in any other type ( 1 to 1 ).
- Reduce - reduce all elements into one ( 2 to 1 ).
- FlatMap - generate a new set of data ( 1 to n ).
- Bulk Map and FlatMap - performance efficient function enables sub-iteration implementations.
- MapByKey - transform all indexed datasets items with the same key ( n to 1 ). 
- __FlatMapByKey__ - export a new set of data from entries grouped by keys.
- __UpdateByKey__ - a function to modify a dataset content.

Other Functions
--------------------

- FDD creation from local memory ( through constructor ).
- Distributed read from file through constructor - each process read from a global file offset.
- collect - get a local copy of the dataset ( send the distributed data to the driver process ).
- coutByKey - just like a histogram ( count occurrence of every key and send to driver process ).
- groupByKey - Group a dataset data by key, data with the same key migrates to a single machine.
- printInfo - Prints runtime information of all tasks
- printHeader - Prints the header of the runtime information
- updateInfo - Prints runtime information for all tasks called after last updateInfo (useful for program status update).
- __Global variables__ - Global variables that can be modified by the driver process transparently.

Release Oprimizations:
-------------------

- Memmory leak plug.

Examples:

__Pagerank__ - (w/ and wo/ bulk) http://en.wikipedia.org/wiki/PageRank
__Latency test__ - Tests Framework latency woth O(1) functions.


Implementation planned for next releases:
------------------------------

_(in order of priority)_

- Cogroup Optimization.
- Load Redistribution/Tune
- Aditional function arguments - Arguments passed with custom function pointer ) ex.:  myFdd->map(&mapFunc, arg1, arg2); 
- Distributed directory read - Each process reads a local file from a directory (simulate a DFS)
- HDFS support
- Fault Tolerance
  - Dataset data replication
    - Process restart/replacement

