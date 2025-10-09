To profile a kernel on the ferranti cluster one first needs to allocate a compute node with:

- `srun --job-name "InteractiveJob" --partition=h100-ferranti --ntasks=1 --nodes=1 --gres=gpu:1 --time 0:30:00 --pty bash`

This will allocate a H100 for 30 Minutes. One will connect to a bash session as soon as the required ressources are ready.

One needs to export the right folder to make `nvcc` and `ncu` available with:

- `export CUDA_VER=12.2 ; export PATH=/usr/local/cuda-$CUDA_VER/bin:$PATH ; export LD_LIBRARY_PATH=/usr/local/cuda-$CUDA_VER/lib64:/usr/local/cuda-$CUDA_VER/extras/CUPTI/lib64:$LD_LIBRARYH`

To then run C++20 code one needs to select the right toolkit with:
- `source scl_source enable gcc-toolset-11`

After compiling the program using `nvcc -lineinfo ...` (`-lineinfo` is required for including the source) with `make` one can profile the application with:

- `ncu -f -o NAME_OF_REPORT --set full --import-source yes  ./application further_arguements`