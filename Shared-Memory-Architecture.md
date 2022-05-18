In the previous speedup example, we used [OpenMP](https://en.wikipedia.org/wiki/OpenMP), an API for writing multithreaded applications.

An important note when designing high performance applications is that the parallel algorithm needs to effectively utilize the compute resources that derive from the memory architecture of the physical machine. OpenMP helps us effectively utilize the shared memory compute resources on the CPU by allowing us to tell the computer to "execute this part of the code in parallel." In essence, OpenMP is a [parallel programming model](https://en.wikipedia.org/wiki/Parallel_programming_model) for CPU parallel execution.


In order to facilitate the development of appropriate solutions on numerous system architectures, parallel programming models exist as an abstraction for expressing algorithms with respect to the hardware. There are several parallel programming models that are currently used HPC systems. 

![programmingmodels](https://user-images.githubusercontent.com/38857089/166310586-1437f9c5-154d-483f-a4cc-052753ebb72a.png)




Both OpenMP and Kokkos are [_shared memory programming models_](https://en.wikipedia.org/wiki/Shared_memory#:~:text=Shared%20memory%20is%20an%20efficient%20means%20of%20passing,threads%2C%20is%20also%20referred%20to%20as%20shared%20memory.) designed for shared memory machines.  

Shared memory machines are computers that are composed of multiple processing elements that **_share_** an address space. These are further divided into two classes:

* **Symmetric multiprocessor (SMP):**  a shared address space with 
“equal-time” access for each processor, and the OS treats every 
processor the same way.

![uma](https://user-images.githubusercontent.com/38857089/166312025-a754a93b-81b8-492a-b6b4-05f8d4ec7616.png)


* **Non Uniform address space multiprocessor (NUMA):** different memory regions have different access costs … think of memory segmented into “Near” and “Far” memory 

![numa](https://user-images.githubusercontent.com/38857089/166311686-66bc1848-76f2-4b3f-a51c-cf028e0f4265.png)

For this project, I ran my code on a NUMA shared memory compute node with two numa regions. You can view some of the machine specs and these numa regions from the Linux Shell Command **lscpu** as seen [here](https://github.com/tommygorham/modern-cpu-gpu-programming/wiki/Architecture-Specific-Optimizaitons#or-by-setting-this-at-compile-time)

# Features of a shared memory program

* One process and lots of threads that communicate by sharing variables

* Threads interact through reads/writes to a shared address space

* OS scheduler decides when to run which threads

* A **race condition** happens when the program's outcome changes as the threads are scheduled differently

* **Synchronization** can be used to protect such conflicts and assure correct results, but it is expensive

* Memory access patterns can be optimized to reduce the need for synchronization

[Next: Heterogenous System Architectures](https://github.com/tommygorham/modern-cpu-gpu-programming/wiki/Heterogenous-Architectures)