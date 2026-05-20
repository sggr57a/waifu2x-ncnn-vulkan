# AGENTS.md

## Cursor Cloud specific instructions

This is **waifu2x-ncnn-vulkan**, a C++ CLI tool for image upscaling/denoising using Vulkan GPU compute. See `README.md` for full usage and build docs.

### Build

```bash
cd /workspace
mkdir -p build && cd build
cmake -DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++ ../src
cmake --build . -j $(nproc)
```

- You must specify `gcc`/`g++` explicitly because the default Clang compiler cannot find `libstdc++` in this environment.
- CMake warnings about `cmake_minimum_required` ordering are from upstream and are harmless.

### Running

The built binary is at `build/waifu2x-ncnn-vulkan`. This VM has no Vulkan GPU, so always use `-g -1` for CPU fallback mode:

```bash
./build/waifu2x-ncnn-vulkan -i images/0.jpg -o output.png -n 2 -s 2 -g -1 -m models/models-cunet
```

The `vkCreateInstance failed -9` messages on startup are expected (no GPU driver) and do not affect CPU-mode operation.

### Models

Three model sets are in `models/`:
- `models-cunet` (default) — general-purpose denoise + upscale
- `models-upconv_7_anime_style_art_rgb` — anime-style art
- `models-upconv_7_photo` — photographs

### Testing

There are no automated tests in this project. Verify correctness by upscaling a sample image and checking the output dimensions/format.

### Lint

This is a pure C++ project with no linter configuration. Use standard C++ practices.

### Dependencies

System packages required: `libvulkan-dev`, `glslang-tools`, `glslang-dev`. Git submodules (`src/ncnn`, `src/libwebp`) must be initialized before building.
