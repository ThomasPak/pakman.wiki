In this example, we will demonstrate how to set up an ABC rejection workload
with Pakman.  We assume that you have already built Pakman.  If this is not the
case, see
[README.md](https://github.com/ThomasPak/pakman/blob/master/README.md) for
instructions.

All the example code can be found in the directory
`build/examples/biased-coin-flip`, where `build` is the **build directory**,
and you are encouraged to try out the terminal commands as you go through the
example.  Throughout the tutorial, we assume that the current directory is
`build/examples/biased-coin-flip`.

# Introduction

Suppose we have a biased coin that lands on heads with probability `q` and on
tails with probability `1 - q`.  We do not know what this probability `q` is,
but we can perform an experiment to see what values of `q` are more or less
likely.  Hence, the parameter we want to infer is `q` and the data that we
observe in an experiment is the number of heads `x`.

As an example, suppose that we flip a coin 20 times and it lands on heads 5
times.  The *observed* data, which we denote as `x0`, is therefore equal to 5
(`x0 = 5`).

## Model

If we make a particular guess for the value of `q` (we denote our guess by
`q*`), we can simulate coin flips *in silico* by drawing random numbers
uniformly distributed between 0 and 1, and counting the number of random
numbers that are below `q*`.  The number of times that the random numbers fall
below `q*` is the *simulated* data, which we denote as `x*`.

This type of stochastic process is an example of a [Bernoulli
process](https://en.wikipedia.org/wiki/Bernoulli_process). Therefore, we can
derive that that the outcome (number of heads) obeys a [binomial
distribution](https://en.wikipedia.org/wiki/Binomial_distribution).  We know
the analytical likelihood in this simple example, so it is not actually
necessary to use an ABC method for Bayesian inference.  However, it is useful
to demonstrate the ABC rejection method on a problem where we know its
analytical solution so that we can compare the numerical and analytical results
and check that our implementation works as expected.

## Distance function

In order to perform the ABC rejection method, we need to be able to compare the
observed data `x0` with the simulated data `x*`.  Concretely, we need a
distance function that takes `x0` and `x*` as arguments and quantifies how
different `x0` and `x*` are.  In this example, we define the distance function
as `d(x0, x*) = abs(x0 - x*)`, where `abs` is the absolute value function.

## Prior distribution

We consider all possible values of `q` equally likely prior to running the
experiment, hence the prior distribution is the uniform distribution on the
domain `[0, 1]`, also known as the standard uniform distribution.

## The ABC rejection method

Given a tolerance `epsilon` and the observed number of heads `x0`, the ABC
rejection method consists of the following concrete steps:

1. Sample a candidate parameter `q*` uniformly from `[0, 1]`.
2. Simulate 20 coin flips with the probability of heads `q*` and count the
   number of simulated heads `x*`.
3. - If `abs(x0 - x*) <= epsilon`, accept `q*`.
   - Else, reject `q*`.
4. Repeat steps 1-3 until the desired number of accepted parameters has been
   reached.

The accepted parameters constitute the final output of the ABC rejection
method.  These parameters are samples from the approximate posterior
distribution.

# Implementation

For general ABC rejection inference problems, the structure of the algorithm
remains the same.  However, the model, distance function and prior distribution
are problem-specific.  Likewise, the way in which parameters and data are
represented depends on the problem.

There are two key features that make Pakman's modular framework adaptable to
any problem.  Firstly, all problem-specific tasks are performed by **user
executables** that are provided to Pakman by the user.  Secondly, these user
executables communicate with Pakman through standard input and output using a
rigorously defined text interface.  For a detailed documentation of the user
executable interface, see
[here](https://github.com/ThomasPak/pakman/wiki/User-executable-interface).

Conceptually, these user executables serve the same purpose as *functions* in
programming languages; they accept an input, perform a computational task and
return an output.  However, because Pakman calls executables instead of
functions, there are no restrictions on the implementation of the model,
distance function or prior sampler.  The user can make use of any programming
language, scripting language, software package or library that they wish.
Moreover, no user-written code ever has to be compiled into the Pakman
executables because user executables are compiled separately.

Furthermore, the text interface provides convenience, because the user can test
user executables in the shell before using it with Pakman. It also gives users
the freedom to represent parameters however they want.  The only constraint on
parameters is that they fit on a single, unbroken line.  In other words,
parameters cannot contain any newline characters.

The issue of how to represent simulated and observed data in Pakman is
sidestepped by combining the tasks of simulation and data comparison in a
single executable (see below under simulator).

We will now demonstrate these concepts by implementing a prior_sampler to
perform step 1 of the ABC rejection method, and simulator to performs steps 2
and 3.

## Prior_sampler

As mentioned before, the prior distribution is a uniform distribution on the
domain `[0, 1]`.  Therefore, we construct the **prior_sampler** as a program
that samples a random number from a uniform distribution and writes it to
standard output (stdout).  We implement this in the Python script
`prior-sampler.py` as follows:

```Python
from numpy.random import uniform
from sys import argv, stdout, stderr

# Process arguments
if len(argv) != 3:
    stderr.write("Usage: {} Q_LOW Q_HIGH\n"
            "Sample from a uniform distribution with "
            "lower bound Q_LOW and upper bound Q_HIGH\n".format(argv[0]));

    exit(1)

q_low = float(argv[1])
q_high = float(argv[2])

# Sample from uniform distribution
q_sampled = uniform(low=q_low, high=q_high)

# Print sampled parameter
stdout.write("{}\n".format(q_sampled))
```

We can test whether the prior_sampler works as intended by testing it in the
shell:

```
$ python prior-sampler.py
Usage: prior-sampler.py Q_LOW Q_HIGH
Sample from a uniform distribution with lower bound Q_LOW and upper bound Q_HIGH
$ python prior-sampler.py 0 1
0.352768109103
```

This is very similar to how Pakman works: during execution, Pakman executes the
command `python prior-sampler.py 0 1` and saves the standard output (in this
case `0.352768109103`).

The string `0.352768109103` is a text representation of the sampled parameter.
Pakman does not attempt to further interpret or process the string; it only
cares about receiving a single line of text from the prior_sampler that it can
pass on to other user executables.  It is the responsibility of other user
executables to then interpret the string, as we will see when we describe the
simulator.

## Simulator

The prior_sampler executable performs step 1 of the ABC rejection algorithm.
The **simulator** on the other hand performs steps 2 and 3 of the algorithm.
We decided to combine these tasks into a single executable to reduce the
required bandwidth; no data, simulated or observed, is ever seen by Pakman.
Rather, it is used internally by the simulator to check whether it is
sufficiently similar to the observed data.  The simulator only needs to
communicate a binary choice between acceptance and rejection to Pakman.

An additional benefit of this approach is that it supports ABC methods with a
tight coupling between simulation and data comparison.  For example, early
rejection methods compute intermediate values for the distance between observed
and simulated data and stop the simulation as soon as it becomes clear that the
distance will exceed the tolerance, instead of simulating until completion.

Because Pakman does not see any data, it is the responsibility of the
simulator to retrieve the observed data.  In our case, we save the observed
data to a file that the simulator reads from.

Thus, our simulator will perform three discrete tasks:

- Simulate 20 coin flips with a given probability of heads `q*` to obtain the
  simulated number of heads `x*`.
- Read a data file containing the observed number of heads `x0`.
- Calculate the absolute difference of the simulated and observed data and
  accept if it is lower than the given tolerance `epsilon`.

We specify the name of the data file containing the observed data as a
command-line argument to the simulator.  The Python script `simulator.py` is:

```Python
from numpy.random import uniform
from sys import argv, stdin, stdout, stderr

# Process arguments
if len(argv) != 2:
    stderr.write("Usage: {} DATAFILE\n"
            "Read number of heads from DATAFILE, "
            "epsilon and parameter from stdin,\n"
            "run simulation and output whether "
            "parameter is accepted or rejected\n".format(argv[0]))

    exit(1)

datafile = argv[1]

# Read epsilon and q from stdin
stderr.write("Enter epsilon\n");
epsilon = int(stdin.readline())

stderr.write("Enter q\n");
q = float(stdin.readline())

# Read datafile into number of heads
with open(datafile, 'r') as dfile:
    obs_num_heads = int(dfile.read())

# Run simulation
sim_num_heads = 0
for i in range(20):
    if uniform() < q:
        sim_num_heads += 1

# If absolute difference is less or equal than epsilon, accept, else reject.
if abs(sim_num_heads - obs_num_heads) <= epsilon:
    stdout.write("accept\n")
else:
    stdout.write("reject\n")
```

We save the observed number of heads into the data file `heads.txt` and test
whether the simulator works correctly.

```
$ python simulator.py
Usage: simulator.py DATAFILE
Read number of heads from DATAFILE, epsilon and parameter from stdin,
run simulation and output whether parameter is accepted or rejected
$ echo 5 > heads.txt
$ python simulator.py heads.txt
Enter epsilon
```

With no further input, the simulator simply stalls.  The reason for this is
that it is waiting to read the tolerance and a parameter `q*` from standard
input (stdin).  As an example, we enter the tolerance `0` and the parameter
`0.5` into the terminal.  It is important that these are entered on separate
lines because the user executable interface specifies that they are on separate
lines.

```
$ python simulator.py heads.txt
Enter epsilon           # stderr
0                       # stdin
Enter q                 # stderr
0.5                     # stdin
Observed heads: 5       # stderr
Simulated heads: 14     # stderr
reject                  # stdout
```

> Comments were added to show to which device (stdin, stdout or stderr) each
> line was written to.

In our example, the simulator simulated 20 coin flips with a probability `0.5`
of falling on heads, resulting in `14` simulated heads.  The absolute
difference with the observed number of heads is equal to `|5 - 14| = 9`, is
greater than the tolerance `0`, so it writes `reject` to standard output
(stdout).

As before, this shell interaction is analogous to how Pakman communicates with
the simulator.  First, Pakman calls `python simulator.py heads.txt`.  Then,
Pakman writes a tolerance and a parameter (here `0` and `0.5`, respectively) to
the stdin of simulator on separate lines.  Finally, it parses the stdout (here
`reject`) and interprets the parameter as either being accepted or rejected.

Note that the prompts for user input were written to standard error (stderr),
and not standard output (stdout).  The reason for this is that Pakman reads
from the simulator's stdout, so if `Enter epsilon` was written to stdout it
would try to parse it as the result of the simulation!  The stderr is safely
ignored however, so we can print prompts and debugging messages there without
interfering with the communication to Pakman.

# Running Pakman serially

Now that we have both the simulator and the prior_sampler, we have enough to
run the ABC rejection method with Pakman.  In this method, Pakman will
repeatedly sample from the prior distribution by calling `python prior-sampler
0 1`, delegate simulation and data comparison to the command `python
simulator.py heads.txt` and finally print the accepted parameters.  The
accepted parameters are samples from the approximate posterior distribution.

The general usage of Pakman is as follows (where `/path/to/build` is the path
to the build directory):

```
$ /path/to/build/src/pakman --help
Usage: pakman <master> <controller> <required args>... [optional args]...
...
```

The *master* argument controls how the simulator is executed; the
`serial` master runs all simulations sequentially, while the `mpi` master
parallelises instances of the simulator using MPI.  In this section, we use
the `serial` master.

The *controller* argument on the other hand determines which inference
algorithm is used and is independent of `master`.  In our case, we use
`rejection` to select the ABC rejection controller.

We must provide the simulator command and the prior_sampler command to
Pakman, as well as the desired number of accepted parameters, the parameter
names and the tolerance.  We do this by providing the commands that we ran
before in the shell to Pakman using command-line arguments.  The example
command to run is then:

```
$ ../../src/pakman serial rejection \
    --number-accept=10 \
    --epsilon=0 \
    --parameter-names=q \
    --simulator="python simulator.py heads.txt" \
    --prior-sampler="python prior-sampler.py 0 1" 
```

> Since we are in the directory `build/examples/biased-coin-flip`, the relative
> path to the Pakman executable is `../../src/pakman`.

If you run this command, you will see that the terminal gets flooded with
messages.  The reason for this is that we added prompts and info messages to
the simulator in order to see what is happening when we run it.  However, when
we are running Pakman, we do not want these messages to clutter the output of
Pakman.  Thus, we add the optional flag `--discard-child-stderr`, which tells
Pakman to discard the stderr of all child processes.

```
$ ../../src/pakman serial rejection \
    --discard-child-stderr \
    --number-accept=10 \
    --epsilon=0 \
    --parameter-names=q \
    --simulator="python simulator.py heads.txt" \
    --prior-sampler="python prior-sampler.py 0 1"
q
0.289359152997
0.18141044574
0.373177600215
0.258312918986
0.249666329989
0.460001668158
0.311056381728
0.151502665438
0.28957701208
0.3084320893
```

The Python scripts for this example can be found in the directory
`build/examples/biased-coin-flip`.  The script
`run-python-abc-rejection-serial-example.sh` will run the above command and
save the accepted parameters in a text file.  The accepted parameters are then
plotted in a histogram, alongside the analytical solution.  We implemented the
plotting code with the Python script `plot-histogram.py`, also in
`build/examples/biased-coin-flip`.

In addition, an equivalent set of user executables was written in C++ that
performs the same tasks, but more efficiently, also located in
`build/examples/biased-coin-flip`.  They can be similarly tested by executing
`run-cpp-abc-rejection-serial-example.sh`.

By default, these scripts will only generate 10 accepted parameters.  When you
call them with an optional integer argument `N`, they will run ABC rejection
until `N` accepted parameters have been obtained.  We ran the ABC rejection
algorithm for `N = 10000` and obtained the following histogram.  The histogram
closely follows the analytical posterior, which validates our implementation.

![Biased coin ABC rejection histogram](images/biased-coin-flip-rejection-histogram.png)

# Running Pakman with MPI

The advantage of ABC methods is that they are extremely generic; they only
require that you are able to run simulations of your model and generate
synthetic data.  On the other hand, you need a large number of simulations to
obtain a representative sample of the posterior distribution.  This can make
ABC methods very inefficient, particularly when simulations are computationally
expensive.

The goal of Pakman is to accelerate ABC methods through parallelisation in an
efficient and portable manner, while preserving the generic nature of ABC
methods by being modular as well.  So far in this tutorial, we have
demonstrated the modular framework of Pakman, which relies on user executables
to perform problem-specific tasks.

We chose to use [MPI](https://www.mpi-forum.org/) for parallelisation because
it is a portable standard for distributed parallel computing that can run on a
large variety of parallel computing architectures, ranging from multicore
machines to large computational clusters.  In order to run Pakman with MPI, you
need to launch Pakman as an MPI program, and select the `mpi` master in the
Pakman command-line options.  For instance, if you want to launch 4 Pakman MPI
processes on the local machine, you would use the following command:

```
$ mpiexec -n 4 ../../src/pakman mpi rejection \
    --discard-child-stderr \
    --number-accept=10 \
    --epsilon=0 \
    --parameter-names=q \
    --simulator="./coin-simulator heads.txt" \
    --prior-sampler="./coin-prior-sampler 0 1"
q
0.33321844506346993
0.12749107865513756
0.32383674348291558
0.20197688579423045
0.21932323933362502
0.10193910345497104
0.41073464344556587
0.36981157401185799
0.33545574697537101
0.225472570433013
```

> Note that the details of how to launch MPI processes depends on the
> particular MPI implementation, so the `mpiexec` command and its command-line
> arguments may be different in your case.  Consult the documentation of your
> MPI implementation for more information.

> We use the C++ user executables instead of the Python user executables
> here because they are more efficient.

Pakman was designed so that each MPI process spawns at most one simulator at a
time.  When a simulation finishes, Pakman launches a new simulation as fast as
possible.  Moreover, Pakman processes minimise the amount of computational
resources that they consume by being inactive most of the time and performing
actions only when necessary, such as when a new simulation needs to be
launched.

Therefore, mapping simulators to computational resources in Pakman follows
a simple rule: **each Pakman MPI process corresponds exactly to one simulator
slot**.  For instance, if your simulator is a single-threaded program and
your machine has 4 cores, then launch 4 Pakman MPI processes.  If you have 2
machines with 4 cores each, then launch 4 Pakman MPI processes on each machine
for a total of 8 MPI processes.

For a concrete example, suppose that there are two quad-core nodes in our
computational cluster, named `node0` and `node1`.  The command to run Pakman to
fully occupy the cluster is:

```
$ mpiexec --hosts node0,node1 -n 8 \
    ../../src/pakman mpi rejection \
    --discard-child-stderr \
    --number-accept=10 \
    --epsilon=0 \
    --parameter-names=q \
    --simulator="./coin-simulator heads.txt" \
    --prior-sampler="./coin-prior-sampler 0 1"
q
0.33220982187926223
0.4388790607899053
0.23406713643036556
0.17053792727322162
0.2978641365495317
0.34377786340277
0.30153807089596724
0.26042404627950322
0.26296932973122983
0.1905691057028073
```

Every MPI implementation has its own strategy for allocating MPI processes to
nodes.  Pakman keeps it simple by maintaining a one-to-one correspondence
between MPI processes and simulators so that allocating MPI processes is the
same as allocating simulators.

The scripts `run-python-abc-rejection-mpi-example.sh` and
`run-cpp-abc-rejection-mpi-example.sh` are found in
`build/examples/biased-coin-flip` and they will run Pakman for the biased coin
problem with the `mpi` master.  By default, CMake will generate an `mpiexec`
command in this script that launches the same number of Pakman MPI processes on
the local machine as the number of physical cores on the local machine.  You
can override this behaviour by specifying the CMake variables
`MPIEXEC_HOSTS_FLAGS` and `MPIEXEC_MAX_NUMPROCS` (see section "Testing on
multiple nodes (advanced)" in
[README.md](https://github.com/ThomasPak/pakman/blob/master/README.md) for
further instructions).
