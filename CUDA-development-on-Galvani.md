- make `nvcc` available: `export CUDA_INSTALL_PATH=/usr/local/cuda`
- use a slightly less outdated C++ host compiler (which supports C++ 20 with the `-std=c++20` flag): `source scl_source enable gcc-toolset-11`
  - (use `scl list-collections` to see which versions are available)
  - (use `gcc --version` to check installed version)
- See also: [[Installing cutlass on galvani cluster]]
- To debug (single-step) CUDA code from within vscode:
  - Set up 2-step tunneling to a non-login node as described in [the cluster documentation](https://portal.mlcloud.uni-tuebingen.de/user-guide/tutorials/vscode/)
  - Connect to the remote host with vscode and open the code directory
  - install the extension "NVIDIA Nsight Visual Studio Code Edition" _in the remote vscode instance_ (not the local one) if not already done.
  - In remote session, make `nvcc` available in `$PATH` and (if needed) use less outdated C++ host compiler (see above)
  - Add the following to `.vscode/launch.json`:

    ```json
        {
            "version": "0.2.0",
            "configurations": [
        {
            "version": "0.2.0",
            "configurations": [
                {
                    "name": "CUDA Nsight Debug",
                    "type": "cuda-gdb",
                    "request": "launch",
                    "program": "${workspaceFolder}/my-executable",
                    "args": [],
                    "stopAtEntry": false,
                    "cwd": "${workspaceFolder}",
                    "cudaDebuggerPath": "/usr/local/cuda/bin/cuda-gdb"
                }
            ]
        }
    ```

  - build with debug symbols: `nvcc` flags `-g -G -O0`
