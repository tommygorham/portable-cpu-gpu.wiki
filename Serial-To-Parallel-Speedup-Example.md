# Serial Compute Pi 
```c
...
         static long num_steps = 100000000;

         start_time = omp_get_wtime();
         for (i=1;i<= num_steps; i++){
         x = (i-0.5)*step;
         sum = sum + 4.0/(1.0+x*x);
         }
	  pi = step * sum;
	  run_time = omp_get_wtime() - start_time;
}	
```

# Parallel with 2 Threads 
```c
...
#define NUM_THREADS 2
          omp_set_num_threads(NUM_THREADS); 
	  start_time = omp_get_wtime();
	  #pragma omp parallel for private(x) reduction(+:sum)
	  for (i=1;i<= num_steps; i++){
		  x = (i-0.5)*step;
		  sum = sum + 4.0/(1.0+x*x);
	  }

	  pi = step * sum;
	  run_time = omp_get_wtime() - start_time;	
```
## Results on a 4 Core CPU with 8 Threads (2 threads per core) 
 
***
Logical Cores = Physical Cores * Threads per core

![2threads_speedup](https://user-images.githubusercontent.com/38857089/166307608-fd512503-32e0-403e-9c40-6eb4742c345a.png)

## Speed up 

***
speedup = Serial / Parallel
speed up = 1.90 (about twice as fast with 2 Threads as opposed to 1) 

