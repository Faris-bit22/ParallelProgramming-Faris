# LAB09 - BabelStream

**Student:** Faris Gabela

**Course:** IT2004 - Parallel Programming

## 1. Introduction

The goal of this lab is to test and compare memory
bandwidth using OpenMP on a CPU and OpenCL on an
integrated GPU.

## 2. Hardware

- CPU: Intel Core i7-4600U
- CPU cores: 2
- CPU threads: 4
- GPU: Intel HD Graphics 4400
- Operating system: Windows 11 and WSL Ubuntu

My laptop does not have a dedicated GPU.

## 3. OpenMP

The CPU benchmark was compiled and executed in Ubuntu.

### Compilation

    cd omp
    make

### Execution

    OMP_NUM_THREADS=4 ./omp-stream --float --arraysize 4194304 --numtimes 100

## 4. OpenCL

The integrated GPU was not available in WSL.
Because of this, I compiled the program for Windows
using the MinGW cross-compiler.

### Compilation in WSL

    cd ocl
    mkdir -p windows-include
    cp -r /usr/include/CL windows-include/
    make windows

### Execution in Windows PowerShell

    .\ocl-stream.exe --list

    .\ocl-stream.exe --device 0 --float --arraysize 4194304 --numtimes 100

The GPU does not support double precision in this
OpenCL implementation, so I used float precision.

## 5. Test Configuration

- Precision: float
- Array elements: 4194304
- Number of repetitions: 100
- Total memory size: 50.3 MB
- OpenMP threads: 4

## 6. Benchmark Results

| Function | CPU (MB/s) | GPU (MB/s) |
|----------|-----------:|-----------:|
| Copy     | 12983.954  | 17494.490  |
| Mul      | 12451.548  | 17385.716  |
| Add      | 13063.654  | 17302.045  |
| Triad    | 13318.422  | 17021.186  |
| Dot      | 17207.401  | 15520.089  |

The GPU achieved higher memory bandwidth in four
operations. The CPU was faster in the Dot operation.

## 7. Triad Benchmark

I also tested the Triad operation separately.

| Device | Runtime (s) | Bandwidth (GB/s) |
|--------|------------:|-----------------:|
| CPU    | 0.43977     | 11.445           |
| GPU    | 0.31625     | 15.915           |

The GPU achieved approximately 39.1% higher bandwidth
in the separate Triad test.

## 8. Problems and Limitations

- The integrated GPU was not detected in WSL.
- OpenCL was executed directly on Windows.
- The GPU required float precision.
- Both full float benchmarks reported a Dot sum
  validation error.
- The separate Triad tests reported no validation error.
- The CPU used BabelStream 5.0 and the GPU used 3.4.
- Different operating environments and versions may
  affect the comparison.

## 9. Screenshots

### CPU Results

![CPU Results](screenshots/cpu_results.png)

### GPU Results

![GPU Results](screenshots/gpu_results.png)

### CPU Triad

![CPU Triad](screenshots/cpu_triad.png)

### GPU Triad

![GPU Triad](screenshots/gpu_triad.png)

### OpenCL Devices

![OpenCL Devices](screenshots/gpu_devices.png)

## 10. AI and Gaming

The theoretical part is available in
[AI_vs_Gaming.md](AI_vs_Gaming.md).

## 11. Conclusion

In my tests, the integrated GPU achieved higher
memory bandwidth in most operations.

The separate Triad benchmark also showed better
memory bandwidth on the GPU.

This lab helped me understand the differences
between OpenMP and OpenCL.

## Source Code

The original BabelStream source code was provided
in the course repository.# ParallelComputing
