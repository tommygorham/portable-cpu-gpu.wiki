The [_Monte Carlo Simulation_](https://www.ibm.com/cloud/learn/monte-carlo-simulation) is a mathematical technique which is used to estimate the possible outcomes of an uncertain event. For this example, we will use the Monte Carlo technique to compute [_pi_](https://en.wikipedia.org/wiki/Pi#:~:text=The%20number%20%CF%80%20%28%2F%20pa%C9%AA%20%2F%3B%20spelled%20out,formulas%20in%20all%20areas%20of%20mathematics%20and%20physics.)

Innately, the Monte Carlo calculation is one that repeats the same step many times, hereby making it a good candidate for parallelization. Furthermore, its an excellent prospect for establishing a portable CPU/GPU solution, as factors like: 
* High memory requirements
* Random memory access patterns
* Divergent algorithms

 
create an interesting challenge when attempting to port to the GPU. 


## Setting up the program 
Per the nature of the problem, we can make use of multiple processors by implementing a SIMD (Single Instruction, Multiple Data) solution such that we  
run copies of the program on different processors, and then add up the results at the end.