<h1 align="center">HARDWARE-CONSCIOUS PERFORMANCE ENGINEERING</h1>

<p align="center">
  <strong>Parthsinh R. Thakor</strong><br>
  Department of Computer Science and Engineering<br>
  IIT Bombay<br>
  parthsinh@cse.iitb.ac.in
</p>

## Overview

CS683 Programming Assignment 1 explores how the cache hierarchy, instruction-level
parallelism, and SIMD affect the performance of numerical kernels.

The project implements staged optimizations for 2D convolution and single-precision
matrix multiplication, with an integration path for the matrix kernel in llama.cpp.

## Implementations

| Task | Workload | Techniques |
| --- | --- | --- |
| [Task 1](task1/README.md) | 2D convolution | Loop reordering, loop unrolling, cache tiling, AVX2/FMA, and a combined implementation |
| [Task 2](task2/README.md) | Matrix multiplication (SGEMM) | AVX2/FMA, cache blocking, software prefetching, and a combined implementation |

## Requirements and run

Use an x86-64 machine with AVX2 and FMA support, a C++17 compiler, and GNU Make.
The task Makefiles use fixed compiler flags to compare the optimization stages.

```sh
make -C task1
./task1/bin/conv

make -C task2
./task2/bin/matmul
```

For custom benchmark dimensions and individual optimization stages, see the task
READMEs. The optional llama.cpp experiment also requires CMake, Python 3, curl,
and network access:

```sh
make -C task2 llama-demo
```

## Repository layout

| Path | Contents |
| --- | --- |
| `task1/src/`, `task1/include/` | Convolution implementations and benchmark support |
| `task2/src/`, `task2/include/` | Matrix multiplication implementations and benchmark support |
| `task2/llama/` | llama.cpp integration scripts and SGEMM adapter |
| `task1/task1_report.pdf` | Convolution report |
| `task2/task2_report.pdf` | Matrix multiplication report |
| `plots/` | Speedup and prefetching plots |

## Contributors

Developed collaboratively in [QbitCloud/CS683-Assignment1](https://github.com/QbitCloud/CS683-Assignment1).

- [Parthsinh R. Thakor](https://github.com/PARTH-THAKOR)
- [Deva](https://github.com/deva-narayana-babu)
- [Amey Dhoke](https://github.com/AmeyDhoke)
- [Sumit](https://github.com/sumit-chavan-1)
