- **CTA** [cooperative thread array](https://docs.nvidia.com/cuda/parallel-thread-execution/index.html#cooperative-thread-arrays): almost synonym for thread blocks, executes threads in groups of warps in SIMT fashion, threads can comminucate through shared memory
- [**clusters of CTA's**](https://docs.nvidia.com/cuda/parallel-thread-execution/index.html#cluster-of-cooperative-thread-arrays): an optional middle layer of hierarchy, availably for >= `sm90`

