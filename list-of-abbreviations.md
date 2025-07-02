- **CTA** [cooperative thread array](https://docs.nvidia.com/cuda/parallel-thread-execution/index.html#cooperative-thread-arrays): A group of threads, nearly synonymous with a thread block, that executes in a SIMT (Single Instruction, Multiple Threads) fashion—organized in warps. Threads within a CTA can communicate via shared memory.
- [**clusters of CTA's**](https://docs.nvidia.com/cuda/parallel-thread-execution/index.html#cluster-of-cooperative-thread-arrays): An optional intermediate layer, available on devices with compute capability ≥ `sm90`

