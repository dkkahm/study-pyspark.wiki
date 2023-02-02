### Driver
- spark.driver.memory
  - JVM Memory
- spark.driver.memoryOverhead = 0.1 (default)
  - max(10% of JVM Memory or 384 MB)
  - Used by the container process or any other non JVM process within container like Python Driver

### Executor
- Overhead Memory
  - spark.executor.memoryOverhead = 0.1 (default)
  - Some 300 to 400 MB of this is constantly consumed by  the container processes and other internal processes
    - So your PySpark will get approximately 400MB
  - In fact, the overhead is also used for network buffers.
    - So you will be using overhead memory as you shuffle exchange or reading partition data from remote storate etc
- Heap Memory
  - spark.executor.memory
- Off Heap Memory
  - spark.memory.offHeap.size
- PySpark Memory
  - spark.executor.pyspark.memory
- Maximum allowed value depends on yarn configurations (physical limit)
  - yarn.scheduler.maximum-allocation-mb
  - yarn.nodemanager.resource.memory-mb

### Executor's JVM Heap Memory
- Reserved Memory
  - 300 MB
  - Fixed Reserve for Spakr Engine
- Spark Memory
  - spark.memory.fraction = 0.6 (default)
  - Used for DataFrame
    - Operations
    - Caching
- Uesr Memoroy
  - 1 - spark.memory.fraction (default 40%)
  - Used for non-DataFrame operations
    - User-defined data structures
    - Spark internal metadata
    - UDFs created by user
    - RDD conversion operations
      - only if you apply RDD operations directly in your code
    - RDD lineage and dependecy
    - metadata and other internal things ...

### Executor's Spark Memory
- Storage Memory Pool
  - spark.memory.storageFraction = 0.5 (default)
  - Cache memory for DataFrame
  - long term
- Executor Memory Pool
  - Buffer memory for DataFrame Operations
    - join, aggregate, calculation, ...
  - for short lived object, free it immediately as soon as your execution is complete

### Compute-view of executor (CPU)
- CPU Cores -> CPU Slots (Threads) -> Parallel Tasks in these slots
  - spark.executor.cores
    - should not go beyound 5 cores
- How Tasks use memory in Executor Memory Pool ?
- Static memory management (before spark 1.6)
  - Equally divided Executor Memory Pool per slot
- Unified memory management (current)
  - tries to implement fair allocation amongst the active tasks.
    - the task will demand the execution memory and the unifed memory manager will allocate it from the pool
    - if the executor memory pool is fully consumed, the memory manager can also allocate executor memory from the storage memory pool as long as we have some free space
      - the opposite is also possible (borrow executor memory pool to cache)
      - borrowed memory will be evicted if storage memory is needed (vice versa, evicted storage memory is spilled to disk)
  - when storage pool and execute pool are full, but more execute memory is needed
    - the executor will try to spill few things to the disk and make some more room for itself.
      - if you have things that you cannot spill to disk, OOM occured

### Executor's Off Heap Memory
- JVM Heap is subject to garbage collection
- Spark 3.x was optimized to perform some operations in the off heap memory
  - no GC for Off-heap memory
- Spark will use the off-heap memory to extend the size of spark executor memory and storage memory
  - The off-heap memory is some extra space
  - if needed, Spark will use it to buffer spark DataFrame operations and cache the DataFrames
  - indirect method of increqasing the executor and storage memory pools
- PySpark Worker uses overhead memory
  - if you need more off-heap overhead memory, you can set that extra memory requirement using spark.executor.pyspark.memory
- configurations
  - spark.memory.offHeap.enabled
  - spark.memory.offHeap.size
  - spark.executor.pyspark.memory
- 
