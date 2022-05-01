## Project Description
Welcome to the Modern CPU-GPU Wiki Page, an effort to delineate contemporary high-performance computing (HPC) practices on heterogeneous system architectures. The goal of this project is to centralize the knowledge that is needed for programming manycore computer clusters with GPU accelerators using a C++ parallel programming model for performance portability called [_Kokkos_](https://kokkos.org/). After reviewing the appropriate topics and demonstrating how to effectively implement Kokkos syntax, we then analyze the performance and portability of 4 principal parallel programs that are written using C++ and Kokkos. Ideally, the combination of critical explanations, key examples, and robust performance metrics will establish a useful code base that demonstrates how to write single-source, parallel programs that are able to compile for the CPU or the GPU without the need to rewrite the code. 

## To Make Use Of This Repository
**For Intermediate Users:** I have included fundamental explanations of necessary topics, short and sweet example programs, technical discussions of certain implementations, and performance analysis of my results on different machine architectures. After reading though this page start [_here_](https://github.com/tommygorham/modern-cpu-gpu-programming/wiki/What-is-HPC%3F)


**For Advanced Users:** or those that do not need an exposition, you can hop right in to the program source code [_here_](https://github.com/tommygorham/modern-cpu-gpu-programming/tree/main/Program1), the performance analysis _here_, or you can jump to the [_build instructions here_](https://github.com/tommygorham/modern-cpu-gpu-programming#build-instructions) to reproduce this analysis on a cluster of your own. Lastly, please do not hesitate to let me know how your results compare! 

## Essential Prerequisite
* A firm understanding C++ or C

## Useful Prerequisites  
* Preferably you have a device with a [GPU](https://en.wikipedia.org/wiki/Graphics_processing_unit) or access to a cluster with GPU(s) to run the example code and compare performance 
* SSH and basic Linux commands if you are using a cluster  
* Parallel programming shared memory architectures with [OpenMP](https://en.wikipedia.org/wiki/OpenMP) _(Kokkos is a shared memory programming model and the syntax is similar to that of OpenMP)_
* Using something like CUDA, OpenCL, HIP, etc for GPUs 


## The Problem 
As modern HPC systems, namely [_supercomputers_](https://en.wikipedia.org/wiki/Supercomputer), increase in scale and heterogeneity, so does the difficulty of efficiently leveraging a broader range of diversified compute resources. Thus, the increase in the number of heterogenous system architectures (meaning those that contain at least one accelerator such as a GPU), along with the variance in the manufacturer of the GPU chip itself (e.g., NVIDIA, AMD, Intel, etc.) have created new obstacles for large-scale scientific applications. These obstacles are primarily regarding the applications' development, maintenance, and capability to effectively exploit diverse system architectures in order to achieve theoretical performance in a hardware agnostic way.


## In Other Words 
High performance computing applications currently have a large demand for solutions that can perform parallel execution on CPUs and/or GPUs, without having to rewrite thousands of lines of code to cope with the architecture of the system its running on.  

## An Intriguing Goal
Create a unified programming model to simplify modern HPC codes by expressing generic parallelism via single-source implementations that are capable of leveraging any of the current and future heterogenous systems at compile-time.  

## A Modern Solution 
By utilizing Kokkos, _(a C/C++ Performance Portability Programming Model_) designed by [Sandia National Laboratories](https://www.sandia.gov/), we can address the problem of increasing heterogeneity seen in modern systems by abstracting diverse CPU and GPU targets without losing performance. 

## CPU-GPU Programming with Kokkos