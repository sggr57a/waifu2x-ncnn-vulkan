# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is **waifu2x-ncnn-vulkan**, a C++ CLI tool for neural network-based image upscaling/denoising. It uses the ncnn framework with Vulkan GPU acceleration. Built with CMake; no web services, databases, or package managers involved.

### Build

```bash
cd /workspace
git submodule update --init --recursive
mkdir -p build && cd build
cmake -DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++ ../src
cmake --build . -j $(nproc)
```

**Gotcha:** The default compiler (Clang 18) fails to link because it cannot find `-lstdc++` in the default search path. Use GCC explicitly via `-DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++`.

### Running

The Cloud VM has no GPU, so always pass `-g -1` to force CPU inference:

```bash
./build/waifu2x-ncnn-vulkan -i images/0.jpg -o output.png -n 2 -s 2 -g -1 -m models/models-cunet
```

The `vkCreateInstance failed -9` messages on startup are expected (no Vulkan-capable GPU in the VM) and harmless — the tool falls back to CPU.

### Models

Three model sets are included under `models/`:
- `models-cunet` (default, highest quality)
- `models-upconv_7_anime_style_art_rgb`
- `models-upconv_7_photo`

### Testing

There is no automated test suite in this repository. Verification is done by running the binary on a sample image and confirming the output dimensions/format. Sample images are in `images/`.

### Lint

No linter configuration exists in this repository.
