<div align="center">

# Custom Image Compression Codec (`POL`)

A lossless image compression codec written from scratch in modern C++17.

*Developed as part of my Master's Thesis at the Faculty of Mechanical Engineering and the Faculty of Mathematics, University of Belgrade*

[![C++](https://img.shields.io/badge/C%2B%2B-17-blue)](#)
[![CMake](https://img.shields.io/badge/CMake-red)](#)
[![stb_image](https://img.shields.io/badge/stb_image-green)](#)
[![Cross-platform build](https://github.com/Link-builds/Image_compression/actions/workflows/build.yml/badge.svg)](https://github.com/Link-builds/Image_compression/actions/workflows/build.yml)

</div>

---

## Overview

A custom lossless image compression encoder and decoder built without external compression libraries, featuring:

- **Variable Block-Size Filtering:** Adaptive spatial prediction evaluated across multiple block sizes, with `8×8` blocks identified as the optimal configuration.
- **Canonical Huffman Coding:** Compact codebook representation paired with custom bit-level I/O.
- **Modern C++17 Architecture:** Strict RAII and smart pointer memory management with zero external runtime dependencies beyond `stb_image` (bundled in `vendor/`) for raw pixel I/O.
- **Automated Evaluation Pipeline:** Processes the entire dataset, outputs reconstructed images, and exports per-image timing and compression metrics to CSV.

## Benchmark Results (Kodak Suite)

Evaluated across all 24 images of the [Kodak Lossless True Color Image Suite](https://r0k.us/graphics/kodak/index.html) (`768×512` px) using the optimal **`8×8` block-size** configuration against PNG (`stb` implementation):

| Metric | This Codec (`POL`) | PNG (`stb`) | Notes |
| :--- | :---: | :---: | :--- |
| **Compression Ratio** | **1.70** | 1.30 | ~30% better compression than `stb` PNG |
| **Avg. Encoding Time** | **50.6 ms** | 55.4 ms | Faster than `stb` PNG |
| **Avg. Decoding Time** | 27.9 ms | **6.9 ms** | Deliberate trade-off (see below) |

> **Architectural Note on Decoding Speed:** Table-based Huffman lookup decoding was intentionally omitted in this implementation to isolate and measure the pure baseline performance of bit-by-bit tree traversal in the thesis evaluation.

## Quick Start

### 1. Build
```bash
git clone https://github.com/Link-builds/Image_compression.git
cd Image_compression
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

### 2. Run Benchmark Suite
The Kodak dataset images are included in the input directory (`./resource/Kodak/`). If you want to use a different dataset, put your images there. To run the main benchmark executable:

```bash
cd build
./MASTER
```
> *Note: Running the full multi-block-size benchmark sweep across all 24 Kodak images takes several minutes to complete.*

**Generated Outputs:**
- Compressed binary files and reconstructed images (including BMP reconstructions of the custom codec outputs) in `./output/`. 
- Detailed per-image compression metrics and encode/decode timings, in `./output/results.csv`

## Outputs & Visualization Scripts

- **Compressed Binaries & CSV Logs:** Raw benchmark metrics and sample outputs from the final evaluation are available in the 'output' folder on [Google Drive](https://drive.google.com/drive/folders/1qBXy9LdvfUVaEJf_HBhhseHgE92jOFRG?usp=sharing).
- **Metric Visualization (Python):** External Python scripts used to parse the generated CSV logs and plot benchmark comparison graphs are available in the same [Google Drive folder](https://drive.google.com/drive/folders/1qBXy9LdvfUVaEJf_HBhhseHgE92jOFRG?usp=sharing).

## Thesis & Citation

This software accompanies the Master's thesis *"Design and Evaluation of a Custom Image Compression Algorithm"* (original title: *"Projektovanje i evaluacija sopstvenog algoritma za kompresiju slika"*), completed at the Faculty of Mechanical Engineering and the Faculty of Mathematics, University of Belgrade (2026), supervised by Doc. dr Mirko Spasić.

The full thesis text (in Serbian) is available [here](https://drive.google.com/file/d/1HNBQj-FdmF1s8l_xQKLGRjGadLRMvmtt/view?usp=sharing).

## License

This project is licensed under the [MIT License](LICENSE).
