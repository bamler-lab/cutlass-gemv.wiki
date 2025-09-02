# Similar Repositories implementing quantized matrix-vector products (mmv):

### [llama2.cpp](https://github.com/ggml-org/llama.cpp/tree/master/ggml/src) implements mat-vec kernels for `cuda`, `webgpu` and others:
Here many different quantization length are supported such as 2,4 bits.
#### cuda:
- [mmvq.cu](https://github.com/ggml-org/llama.cpp/blob/master/ggml/src/ggml-cuda/mmvq.cu) for quantized integer mat-vec products
- [vecdotq.cuh](https://github.com/ggml-org/llama.cpp/blob/c24f4e26883a91219af5acfaf1471ca7ef582683/ggml/src/ggml-cuda/vecdotq.cuh) implements mat-vec for different quantization-levels (see [`vec_dot_q8_0_q8_1_impl`](https://github.com/ggml-org/llama.cpp/blob/c24f4e26883a91219af5acfaf1471ca7ef582683/ggml/src/ggml-cuda/vecdotq.cuh#L179)] for the block quantized 8-bit integer implementation)
- [common.cuh](https://github.com/ggml-org/llama.cpp/blob/c24f4e26883a91219af5acfaf1471ca7ef582683/ggml/src/ggml-cuda/common.cuh#L505)
demonstrates usage of dotproduct intrinsics `dp4a` (dot-product of 4, 8-bit integer and accumulate) on different gpu-vendors (also AMD using ROCm)
- [bitsandbytes](https://github.com/bitsandbytes-foundation/bitsandbytes/blob/ff389db7fc703606e07a5df6dac6d17c83a408b5/csrc/kernels.cu#L2318-L2322) 4-bit gemm implementation listing many cool tricks 

### [llama2.c](https://github.com/karpathy/llama2.c) provides *CPU* implementations for LLM inference:
Andrej Karpathy's simple pure [C `matmul`](https://github.com/karpathy/llama2.c/blob/350e04fe35433e6d2941dce5a1f53308f87058eb/runq.c#L317C1-L342C2) using `#pragma omp parallel for` 

### 