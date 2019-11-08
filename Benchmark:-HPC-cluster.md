In order to test the performance of Pakman, we ran a benchmark on a
high-performance computing (HPC) cluster.

# Setup

The HPC cluster uses Slurm for job scheduling and we performed the test on 16
nodes with 16 CPU cores each. The CPUs were all [Intel Xeon
E5-2650](https://ark.intel.com/content/www/us/en/ark/products/64590/intel-xeon-processor-e5-2650-20m-cache-2-00-ghz-8-00-gt-s-intel-qpi.html)
processors.  We sent a job to the cluster with Pakman to run 4096 simulations
of `scaling/scaling-simulator.sh` with varying numbers of CPU cores used. The
numbers of CPU cores range from 1 to 256 in powers of 2.

# Results

Number of CPU cores | Computation time
-|-
1|3h 35m 50.286s
2|1h 49m 06.142s
4|57m 08.339s
8|30m 02.199s
16|15m 43.652s
32|10m 28.441s
64|3m 53.066s
128|2m 26.269s
256|1m 19.147s

We have plotted the speedup and efficiency (defined with respect to computation
times under ideal linear scaling) using `scaling/plot-scaling.py` below.

![speedup](images/speedup.png)

![efficiency](images/efficiency.png)

# Discussion

The computation times scale roughly linear, although there is a drop in
efficiency at higher core counts. Part of this can be attributed to overhead
involved with to message passing, while part of it may be because of
inefficiencies in the code. Since the average duration of a single simulation
in this example is roughly three seconds, the parallel overhead would have a
smaller impact for longer-running simulations.
