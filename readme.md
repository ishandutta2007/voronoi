# ⚡ High-Performance GPU-Accelerated Voronoi Diagram Renderer

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Demo](https://img.shields.io/badge/Live-Demo-brightgreen.svg)](https://ishandutta2007.github.io/voronoi)
[![Language: C](https://img.shields.io/badge/Language-C99-blue.svg)](https://en.wikipedia.org/wiki/C99)
[![WebAssembly](https://img.shields.io/badge/Build-WebAssembly-orange.svg)](https://webassembly.org/)

A real-time, dynamic **Voronoi diagram** generator rendered entirely on the GPU using **C**, **OpenGL**, **WebGL**, and **WebAssembly (WASM)**.

👉 **[Try the Live WebGL Demo](https://ishandutta2007.github.io/voronoi)** 👈

![Voronoi Diagram GPU Rendering](logo.png)

## 🚀 Key Features

*   **Ultra-Fast GPU Rendering:** Leverages a novel 3D cone-based rendering algorithm for extreme performance.
*   **Single Draw Call Batching:** All seeds are batched into a single draw call, ensuring maximum efficiency and high frame rates even on mobile WebGL environments.
*   **Cross-Platform:** Native builds use **C99** and **OpenGL (GLFW/GLEW)**, while web builds compile to **WebAssembly (WASM)** for execution in any modern browser via **WebGL**.
*   **Zero Dependencies (Web):** The web build runs without any heavy frameworks, purely relying on browser APIs.

## 🧠 How It Works: The 3D Cone Algorithm

Instead of computing the Voronoi cells recursively or using the CPU-bound Fortune's algorithm, this project takes a pure graphical approach. The Voronoi diagram is rendered by drawing a 3D cone for every seed point. By using depth testing in the fragment shader, the intersections of these cones automatically produce a mathematically perfect 2D Voronoi tessellation when viewed from above (orthographic projection).

## 🛠️ Build Requirements

### Native Build (Desktop)
To compile the native OpenGL version, you need:
*   A C99 compliant compiler (GCC, Clang, MSVC)
*   GNU Make
*   GLFW (Graphics Library Framework)
*   GLEW (OpenGL Extension Wrangler)

### Web Build (WebAssembly / WebGL)
To compile the WASM version, ensure you have the LLVM toolchain installed:
*   `clang` (compiled with WebAssembly target support)
*   `wasm-ld` (WebAssembly linker)
*   `wasm-opt` (Binaryen optimizer)

## 💻 Usage & Installation

Clone the repository and use the provided `Makefile` to build the target of your choice.

```bash
# Clone the repository
git clone https://github.com/ishandutta2007/voronoi.git
cd voronoi

# 1. Native Debug Build (Outputs to debug/voronoi)
# Ideal for debugging with GDB or LLDB
make debug

# 2. Native Optimized Release Build (Outputs to build/voronoi)
make build

# 3. WebAssembly (WASM) Build (Outputs voronoi.wasm)
make web 
```

### Running the Native Application
Simply execute the generated binary:
```bash
./build/voronoi
```

### Running the WebAssembly Version
You need to serve the directory using a local web server (opening the HTML directly might cause CORS issues with the WASM module).
```bash
# Using Python 3
python -m http.server 8080

# Or using Node.js (http-server)
npx http-server -p 8080
```
Then navigate to `http://localhost:8080` in your web browser.

## 📄 License

This open-source project is licensed under the [MIT License](LICENSE). Feel free to use, modify, and distribute the code for your own graphics rendering and creative coding projects.

---
*Keywords: Voronoi diagram, WebGL, OpenGL, WebAssembly, WASM, GPU rendering, C99, computational geometry, real-time graphics, creative coding.*
