# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

waifu2x-ncnn-vulkan is a C++ application that upscales images using the waifu2x neural network via the ncnn inference framework and Vulkan compute API. It is a single-binary CLI tool (no web UI, no services to run).

### Build instructions

See `README.md` "Build from Source" section. Summary:

```
git submodule update --init --recursive
mkdir -p build && cd build
cmake -DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++ ../src
cmake --build . -j $(nproc)
```

### Key build caveats

- **Compiler**: The default Clang 18 in the Cloud Agent VM cannot link against libstdc++ (it looks for GCC 14 paths, but only GCC 13 is installed). You must pass `-DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++` to CMake to use GCC 13 instead.
- **Vulkan**: Only `libvulkan-dev` is needed (no GPU or full Vulkan SDK required). The binary falls back to CPU mode (`-g -1`) when no Vulkan-capable GPU is present. The `vkCreateInstance failed -9` messages in the output are expected in environments without a GPU.
- **Submodules**: The project uses git submodules for `ncnn` and `libwebp`. These must be initialized before CMake will configure.

### Running

```
./build/waifu2x-ncnn-vulkan -i input.jpg -o output.png -n 2 -s 2 -g -1 -m models/models-cunet
```

Use `-g -1` for CPU mode in environments without a Vulkan GPU. Sample images are in the `images/` directory.

### Testing

This project has no automated test suite. Validation is done by running the binary on a sample image and verifying the output dimensions match the expected scale factor.

### Lint

No lint tooling is configured for this project.
