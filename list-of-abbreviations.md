- [**CTA** cooperative thread array](https://docs.nvidia.com/cuda/parallel-thread-execution/index.html#cooperative-thread-arrays): A group of threads, nearly synonymous with a thread block, that executes in a SIMT (Single Instruction, Multiple Threads) fashion—organized in warps. Threads within a CTA can communicate via shared memory.
- [**clusters of CTA's**](https://docs.nvidia.com/cuda/parallel-thread-execution/index.html#cluster-of-cooperative-thread-arrays): An optional intermediate layer, available on devices with compute capability ≥ `sm90`
- [**wmma** Warp Matrix Multiply-Accumulate](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#warp-matrix-functions): specialized functions (in C++)/ instructions (in PTX) define matrix operations on a warp level
- [**Cuda Graphs**](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#cuda-graphs): defines a sequence of kernel calls, host functions or memcpys which can be recorded via streams. Recorded graphs have reduced overhead for calling kernels.
- [**HBM** high bandwidth memory](https://en.wikipedia.org/wiki/High_Bandwidth_Memory): memory interface between host and device (current version is HBM3E)
- [**MLIR** Multi-Level Intermediate Representation](https://en.wikipedia.org/wiki/MLIR_(software))

### Hardware components of the GPU
- **GPCs** GPU processing clusters consists of multiple TPCs
- **TPCs** texture processing clusters consists of multiple SMs
- **SMs** streaming multiprocessors, have multiple sub-partitions (Warp Scheduler, Register File, Execution Units/Pipelines/Cores)
- **subpartitions** on a SMs get assigned a **pool** of warps (16 on Volta, 8 on Turing)