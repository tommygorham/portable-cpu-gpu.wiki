High Performance Computing, or "HPC" for short, most generally refers to the practice of aggregating computing power in a way that delivers much higher performance in order to efficiently solve massive computational problems. [Tim Carroll explains this concept here](https://youtube.com/clip/UgkxvhVxVX7SwQTmMCVmlbqzdJHs5gueUdqE) by saying "A long time ago, early physicists realized if they could put more people onto a single problem, they could get the answers faster. Today, if one computer can solve a problem, 5000 computers can solve it even faster." This is the idea of HPC. When we connect multiple computers together in this manner we have effectively created a _computer cluster_. More on this [here](https://github.com/tommygorham/modern-cpu-gpu-programming/wiki/How-Do-Computers-Solve-Problems%3F#computer-clusters).

For now, the takeaway is simply

>  more computers = more computational power = the ability to solve problems faster.

## Why do we need to solve problems faster? 
Though computational power is increasing, so are computational problems and needs. For instance, problems that were once considered "out of reach" such as decoding the human genome, have been solved from past increases of computational power. Furthermore, many extremely complicated problems in various scientific fields are now being worked on through the creation and execution of high-performance scientific computing applications. [Here is a link to a personal favorite](https://www.humanbrainproject.eu/en/). 

Traditionally, HPC applications are written systems programming languages, such as C, C++, and Fortran. This is because these languages are performance focused and sit lower, or closer, to the Operating System hierarchically. This project uses C++, in order to address three important aspects of HPC. 

1. Performance (innately and through lazy evaluation/template metaprogramming)

2. Portability (through abstractions and use of rich libraries)

3. Programmability (generally easier to code than Fortran and C). 

The images below are from a [2020 systematic mapping study](https://www.sciencedirect.com/science/article/pii/S0167819119301759) of programming languages (left) and desired programming language features (right) for data-Intensive HPC applications. Before moving on to the complicated makeup of high-performance compute systems that scientific applications run on to solve problems, lets first review how a singular CPU executes instructions.

[Next: How Do Computers Solve Problems](https://github.com/tommygorham/modern-cpu-gpu-programming/wiki/How-do-computers-solve-problems%3F)

<p float="left">
  <img src="https://github.com/tommygorham/modern-cpu-gpu-programming/blob/main/wiki-images/hpc_langs1.png" width="350" />
  <img src="https://github.com/tommygorham/modern-cpu-gpu-programming/blob/main/wiki-images/HPC_lang2.png" width="400"  />
</p> 






