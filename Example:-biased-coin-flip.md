In this example, we will demonstrate how to set up and run an ABC rejection and
an ABC SMC inference workload with Pakman.  All the code can be found in the
directory `examples/biased-coin-flip`.

# Biased coin flip

Suppose we have a biased coin that lands on heads with probability `q` and on
tails with probability `1 - q`.  We do not know what this probability `q` is,
but we can perform an experiment to see what values of `q` are more or less
likely.

We flip the coin 20 times and observe heads 5 times.  Thus, the parameter we
want to infer is `q` and the observed data is `5`.

## Prior_sampler

If we consider all possible values of `q` equally likely prior to running the
experiment, then the prior distribution is a uniform distribution on the domain
0 to 1.  Therefore, we construct **prior_sampler** as a program that samples a
random number from a uniform distribution and writes it to standard output
(stdout).  We implement this in the Python script `prior-sampler.py` as
follows:

```Python
from numpy.random import uniform
from sys import argv, stdout, stderr

# Process arguments
if len(argv) != 3:
    stderr.write("Usage: {} Q_LOW Q_HIGH\n".format(argv[0]))
    stderr.write("Sample from a uniform distribution with lower bound\n")
    stderr.write("Q_LOW and upper bound Q_HIGH\n")

    exit(1)

q_low = float(argv[1])
q_high = float(argv[2])

# Sample from uniform distribution
q_sampled = uniform(low=q_low, high=q_high)

# Print sampled parameter
stdout.write("{}\n".format(q_sampled))
```

We can test whether **prior_sampler** works as intended by testing it in the
shell:

```
$ python prior-sampler.py
Usage: examples/biased-coin-flip/prior-sampler.py Q_LOW Q_HIGH
Sample from a uniform distribution with lower bound
Q_LOW and upper bound Q_HIGH
$ python prior-sampler.py 0 1
0.352768109103
```

We have now emulated how Pakman calls **prior_sampler**.  Whilst running,
Pakman executes the command
`python prior-sampler.py 0 1`
and parses the output (here `0.352768109103`) as a sampled parameter.

Pakman communicates with all the user-provided components using their standard
input (stdin) and stdout.  Hence, if it works in the shell, it will work with
Pakman.

## Simulator

Our **simulator** needs to perform three distinct tasks:

* Run a simulation with a given parameter.
* Read a data file containing the observed data.
* Compare the simulated and observed data.

We specify the name of the data file containing the observed data as a
command-line argument to **simulator**.  The Python script `simulator.py` is:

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
whether **simulator** works correctly.

```
$ python simulator.py
Usage: simulator.py DATAFILE
Read number of heads from DATAFILE, epsilon and parameter from stdin,
run simulation and output whether parameter is accepted or rejected
$ echo 5 > heads.txt
$ python simulator.py heads.txt
Enter epsilon
```

With no further input, **simulator** stalls completely.  The reason for
this is that it needs to read `epsilon` and a `parameter` from standard input
(stdin).  We can simply type an epsilon `0` and a parameter `0.5` into the
terminal directly.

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

Comments were added to show where each line was written to.

In this example, **simulator** simulated 20 coin flips with a probability `0.5`
of falling on heads.  The absolute difference with the observed number of
heads, `5`, is greater than the tolerance `0`, so it writes `reject` to
standard output (stdout).

Once again, this process is exactly how Pakman communicates with **simulator**
when it is running simulations during an inference workload.

Note that the prompts for user input were written to standard error (stderr),
and not standard output (stdout).  The reason for this is that Pakman reads
from the **simulator**'s stdout, so if `Enter epsilon` was written to stdout it
would try to parse it as the result of the simulation!  The stderr is safely
ignored however, so we print debugging or information messages there without
messing up the communication with Pakman.
