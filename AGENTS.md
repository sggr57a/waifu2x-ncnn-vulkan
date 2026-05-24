# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

waifu2x-ncnn-vulkan is a C++ CLI tool for AI image upscaling/denoising. It compiles into a single binary via CMake. There is no web frontend, no test suite, no linter, and no backend service.

### Build

```sh
mkdir build && cd build
cmake -DCMAKE_C_COMPILER=gcc-13 -DCMAKE_CXX_COMPILER=g++-13 ../src
cmake --build . -j $(nproc)
```

The default C++ compiler (`c++` → `clang++`) cannot link `libstdc++` in the Cloud VM. You **must** specify `gcc-13`/`g++-13` explicitly via `-DCMAKE_C_COMPILER` / `-DCMAKE_CXX_COMPILER`.

### Running the binary

The Cloud VM has no physical GPU. Install `mesa-vulkan-drivers` (provides the lavapipe software Vulkan driver) and set `VK_ICD_FILENAMES` to use it:

```sh
VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/lvp_icd.json ./build/waifu2x-ncnn-vulkan \
  -i images/0.jpg -o /tmp/output.png -n 2 -s 2 -g 0 -m models/models-cunet -t 32
```

**Important**: use `-g 0` (lavapipe GPU device), not `-g -1` (CPU mode). CPU mode (`-g -1`) segfaults because ncnn's Vulkan init path crashes with lavapipe before reaching CPU-only code.

### No lint or test framework

This project has no automated tests, no linter, and no code formatter. Verification is done by building the binary and running it against sample images in `images/`.
