<img src="https://github.com/tommygorham/modern-cpu-gpu-programming/blob/main/wiki-images/instrcycle.png" height="175px" align="right"/>

Traditionally, computers (much like people) break a problem into a discrete series of instructions and then execute these instructions one after the other. _Retrieving_ these instructions, _decoding_ these instructions, and _executing_ these instructions is the job of the **C**entral **P**rocessing **U**nit or the **CPU** in every modern computer. This is the pattern that the CPU follows from boot until it is powered off, and the pattern itself is commonly referred to as the [instruction cycle](https://en.wikipedia.org/wiki/Instruction_cycle). 


## Serial Execution 
When the CPU executes these instructions on a single computer that has a single Central Processing Unit (CPU) where each instruction is executed sequentially, it is called **serial execution**. 

<p align="center">
<img src="https://github.com/tommygorham/modern-cpu-gpu-programming/blob/main/wiki-images/serialexecution.gif" height="250px"/>
</p>

Up until the early 2000s, single CPUs would yield about 50% more performance each year due to design changes (i.e., smaller transistors).

> smaller transistors = faster processors = increased power consumption

For software developers, this meant to wait until the next generation of CPUs were released to get more performance from their applications. 

## Introducing a Problem Rooted in Physics
However, since 2002, single-processor performance improvement has slowed to about 20% per year, and the increased power consumption from designing smaller transistors began to lead to increased heat and unreliable processors. Thus, around this time chip manufacturers began the approach of putting multiple processors on a single circuit as opposed to trying to make single-processors themselves faster. 

## The 21st Century Solution
<p align="center">
<img src="https://github.com/tommygorham/modern-cpu-gpu-programming/blob/main/wiki-images/singlecorevsmulti.png" height="150px"/>
</p>

Around 2005, microprocessor manufacturers had decided that the movement away from single cpu systems to *multi-core processors* where a _core_ = a _CPU_ was the road to increasing performance. 

The caveat here is that adding more CPU processors did not magically improve the performance of the vast
majority of serial programs. Instead, exploiting the increased power of multiple processors on a single chip for increased performance required _parallelism_. Hence, an entirely new programming paradigm was established for writing applications to be run on multiple CPUs. 

## Parallel Computing 
Put simply, _parallel computing_ is the simultaneous use of multiple compute resources to solve a computational problem. ​This requires an additional step at the beginning, when compared to serial execution. 

1. Break the computational problem into discrete parts that can be solved concurrently ​

2. Reduce each part of the problem further into a series of instructions ​

3. Execute the instructions from each part simultaneously on multiple CPUs ​

<p align="center">
<img src="https://github.com/tommygorham/modern-cpu-gpu-programming/blob/main/wiki-images/parallelexecution.gif" width="600px"/>
</p>

### References 
[1] An Introduction to Parallel Programming by Peter S. Pacheco, Ch.1
