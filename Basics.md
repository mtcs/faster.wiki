Faster is a framework designed to make distributed computing easier. It uses distributed datasets called FDDs (Fast Distributed Dataset) as a interface between the programmer and what is going on in the distributed environment. In order to manipulate FDDs data, it offer several high level functions inherited from functional programming.

The Data flow usually comprises of:

* Input Data
* Apply Function(s)
* Output Result


FDD Types
---------

There are tree types of FDDs:

* Basic datasets (FDD<T>) with T = int, long, float, double, vector or string
* Indexed datasets (indexedFdd<K,T>): with K = int, long, float, double or string and T = int, long, float, double, vector or string
* Grouped FDD (groupedFdd<K>): with K = int, long, float, double or string


FDD Functions
-------------

* map (n -> n)
* flatMap (n -> m)
* bulkMap (n -> n)
* bulkFlatMap (n -> m)
* reduce (n -> 1)
* bulkReduce (n -> 1)
* update (n)

Also available on idexed FDDs:

* MapByKey (n -> nk)
* flatMapByKey (n -> m)
* updateByKey (nk)
* groupByKey
* cogroup


Memory Model
------------

When a function is applied to a dataset, a new dataset is generated and the source dataset is and discarded. If the programmer wishes to use a dataset more than one, he needs to cache it calling the cache() function. The exceptions are all update functions, they do not discard any dataset.

Examples of data automatic distruction:

`
auto data = FDD<int>("fileInput.txt");
auto processedData = data->map(&myMap);
`

Examples of data reutilization:

`
auto data = FDD<int>("fileInput.txt").cache();
auto processedData = data->map(&myMap);
auto otherData = data->flatMap(&myFlatMap);
`

