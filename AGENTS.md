# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is **waifu2x-ncnn-vulkan**, a C++ CLI tool for GPU-accelerated image upscaling/denoising using the ncnn inference framework with Vulkan compute. It is a single self-contained binary with no external service dependencies.

### Build

```bash
cd /workspace
git submodule update --init --recursive
mkdir -p build && cd build
cmake -DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++ ../src
cmake --build . -j $(nproc)
```

**Important:** The default `cc`/`c++` on this VM points to Clang, which fails to link against libstdc++. Always pass `-DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++` to CMake.

### Run

The Cloud VM has no Vulkan GPU. Use CPU mode (`-g -1`):

```bash
./build/waifu2x-ncnn-vulkan -i images/0.jpg -o output.png -n 2 -s 2 -g -1 -m models/models-cunet
```

The `vkCreateInstance failed -9` warnings are harmless — they indicate no Vulkan GPU was found, and the tool falls back to CPU.

### Testing

This project has **no automated test suite** (`NCNN_BUILD_TESTS=OFF`). Verify changes by building and running the binary on a sample image. Compare input/output dimensions and inspect the result.

### Lint

No linter is configured in this repository.

### Models

Three pre-trained model sets are included in `models/`:
- `models-cunet` (default, best quality)
- `models-upconv_7_anime_style_art_rgb`
- `models-upconv_7_photo`

### System dependencies

The following must be installed (handled by the update script):
- `libvulkan-dev` (Vulkan headers and libraries)
- `libstdc++-13-dev` (C++ standard library, usually pre-installed)
- `cmake`, `g++` (build tools, usually pre-installed)
