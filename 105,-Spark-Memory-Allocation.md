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