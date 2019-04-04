In this example, we will demonstrate how to set up an ABC rejection workload
with Pakman.  All the code can be found in the directory
`examples/biased-coin-flip` and you are encouraged to try the terminal commands
while going through this example.

# Biased coin flip

Suppose we have a biased coin that lands on heads with probability `q` and on
tails with probability `1 - q`.  We do not know what this probability `q` is,
but we can perform an experiment to see what values of `q` are more or less
likely.  Hence, the parameter we want to infer is `q`.

We flip the coin 20 times and observe heads 5 times.  Therefore, the observed
data is `5`.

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

We can test whether **prior_sampler** works as intended by testing it in the
shell:

```
$ python prior-sampler.py
Usage: prior-sampler.py Q_LOW Q_HIGH
Sample from a uniform distribution with lower bound Q_LOW and upper bound Q_HIGH
$ python prior-sampler.py 0 1
0.352768109103
```

We have now emulated how Pakman calls **prior_sampler**.  Whilst running,
Pakman executes the command
`python prior-sampler.py 0 1`
and parses the output (here `0.352768109103`) as a sampled parameter.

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

With no further input, **simulator** stalls completely.  The reason for this is
that it needs to read `epsilon` and a `parameter` from standard input (stdin).
We can simply type an epsilon `0` and a parameter `0.5` into the terminal
directly.  It is important that these are entered on separate lines because
**simulator** expects this.  Moreover, it is also how Pakman formats the input
to **simulator**.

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
of falling on heads, resulting in `14` simulated heads.  The absolute
difference with the observed number of heads, which is `5`, is greater than the
tolerance `0`, so it writes `reject` to standard output (stdout).

Also here, these steps emulate how Pakman communicates with **simulator**.
First, Pakman calls `python simulator.py heads.txt`.  Then, Pakman writes an
epsilon and a parameter (here `0` and `0.5`, respectively) to the stdin of
**simulator** on separate lines.  Finally, it parses the stdout (here `reject`)
and interprets the parameter as either being accepted or rejected.

Note that the prompts for user input were written to standard error (stderr),
and not standard output (stdout).  The reason for this is that Pakman reads
from the **simulator**'s stdout, so if `Enter epsilon` was written to stdout it
would try to parse it as the result of the simulation!  The stderr is safely
ignored however, so we print debugging or information messages there without
messing up the communication with Pakman.

## Putting it together: ABC rejection

Now that we have both **simulator** and **prior_sampler**, we can run the ABC
rejection method with Pakman.  In this method, Pakman will repeatedly sample
from the prior distribution by calling `python prior-sampler 0 1`, delegate
simulation of sampled parameters and comparison with the observed data to the
command `python simulator.py heads.txt` and finally print the accepted
parameters.  These accepted parameters are samples from the approximate
posterior distribution.

We do this in practice by providing the commands that we ran before in the
shell to Pakman in the command-line arguments.  We also specify the number of
parameters to sample from the posterior and the parameter name.  For
simplicity, we will use the `serial` master here.  The command to run is then:

```
$ pakman serial rejection --number-accept=10 --epsilon=0 --parameter-names=q \
    --prior-sampler="python prior-sampler.py 0 1" \
    --simulator="python simulator.py heads.txt"
```

We added prompts and info messages to **simulator** in order to see what is
happening when we run it.  However, when we are running Pakman, we do not want
these messages to clutter the output of Pakman.  Thus, we add the optional flag
`--discard-child-stderr`, which tells Pakman to discard the stderr of all child
processes.

```
$ pakman serial rejection \
    --discard-child-stderr \
    --number-accept=10 \
    --epsilon=0 \
    --parameter-names=p \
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

This example, as well as an example of an ABC SMC workload, can be run by going
to the directory `examples/biased-coin-flip` and executing the script
`run-python-example.sh`.  In addition, an equivalent set of executable
components to perform the tasks was written in C++, also found in
`examples/biased-coin-flip`.  They can be similarly tested by executing
`run-cpp-example.sh`.  When given an optional integer argument `N` to these
scripts, they will run the ABC methods until `N` accepted parameters have been
reached and plot a histogram of the results.