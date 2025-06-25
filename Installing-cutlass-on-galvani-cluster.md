to install cutlass on the galvani cluster for an A100 (adapted from [here](https://github.com/NVIDIA/cutlass/?tab=readme-ov-file#building-cutlass)) run:
```export CUDACXX=/usr/local/cuda/bin/nvcc
git clone https://github.com/NVIDIA/cutlass.git
export CUDACXX=${CUDA_INSTALL_PATH}/bin/nvcc
mkdir build && cd build
cmake .. -DCUTLASS_NVCC_ARCHS='75;80'          # 80 for A100 and 75 for 2080TI
make test_unit -j8                         # this takes a while
```

To allocate an interactive session on an A100 use:

`srun --job-name "InteractiveJob" --partition=a100-galvani --ntasks=1 --nodes=1 --gres=gpu:1 --time 1:00:00 --pty bash`
