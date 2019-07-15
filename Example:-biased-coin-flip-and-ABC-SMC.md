This example will show you how to apply the ABC sequential Monte Carlo (SMC)
method to the biased coin problem with Pakman.  The tutorial expands on
[Example: biased coin flip and ABC
rejection](https://github.com/ThomasPak/pakman/wiki/Example:-biased-coin-flip-and-ABC-rejection)
and assumes that you have already gone through the ABC rejection example.

# The ABC SMC method

Even after parallelisation, running the ABC rejection method can still be very
time-consuming.  This is especially the case when the prior distribution is
very different from the posterior distribution.  In this scenario, most
candidate parameters will not get accepted and thus a lot of computational
resources are wasted on simulations of parameters that are ultimately
discarded.

The idea behind the ABC SMC method is to gradually "evolve" a population of
parameters through a series of distributions that bridge the gap between the
prior and posterior distributions.  Successive distributions will be relatively
similar so that the acceptance rate at each step, or generation, is
significantly higher than in the ABC rejection method, resulting in a lower
number of simulations required overall.

This is achieved by defining a series of tolerances, `epsilon0, epsilon1, ...,
epsilon(N-1)`, where N is the number of generations.  The tolerances are
ordered in decreasing value `epsilon0 > epsilon1 > ... > epsilon(N-1)`, such
that the parameter population evolves through successively smaller tolerances.

The details of the ABC SMC method can be found in [(Toni et al.
2009)](https://royalsocietypublishing.org/doi/full/10.1098/rsif.2008.0172).  As
in the ABC rejection method, we need a model, a distance function and prior
distribution (we have defined these already in [Example: biased coin flip and
ABC
rejection](https://github.com/ThomasPak/pakman/wiki/Example:-biased-coin-flip-and-ABC-rejection)).
In addition, the ABC SMC method introduces two additional problem-specific
components; a **perturbation kernel** and the calculation of parameter weights.

## Perturbation kernel

At every generation in the ABC SMC method, populations from the previous
population are "perturbed" to obtain candidate parameters for the next
population.  The perturbed parameter is sampled according to a perturbation
kernel that explores the local environment of the source parameter in parameter
space.  In this example, we sample from a normal distribution that is centred
on the source parameter with a standard deviation of `0.1`.

We have used a constant perturbation kernel, but in the general case the
perturbation kernel may be different depending on the generation.  For example,
we may want to initially have a wide perturbation kernel that samples a large
local area, but have a narrower perturbation kernel as the population of
parameters closes in on the posterior distribution.

## Parameter weights

After sampling a new parameter population, every parameter is assigned a weight
based on the probability density of the prior distribution and the perturbation
kernel.  The parameters to be perturbed in the next generation are then chosen
from the population based on these weights.  In order to calculate these
weights, Pakman thus needs to be able to evaluate these probability density
functions.

# Implementation

In order to perform the problem-specific task of sampling from the perturbation
kernel, we introduce the user executable **perturber**.  Moreover, evaluating
the prior distribution and the perturbation kernel are separate tasks, so they
are performed by different user executables.

## Prior_pdf

The probability density function of the standard uniform distribution is
relatively simple to compute.  In this case, if the parameter lies within the
domain `[0, 1]`, then the probability density is `1`, else `0`.  We implement a
more general version of this in `prior-pdf.py` as follows:

```Python
from sys import argv, stdin, stdout, stderr

# Process arguments
if len(argv) != 3:
    stderr.write("Usage: {} Q_LOW Q_HIGH\n"
            "Return probability density of uniform distribution with \n"
            "lower bound Q_LOW and upper bound Q_HIGH "
            "for given parameter\n".format(argv[0]))

    exit(1)

q_low = float(argv[1])
q_high = float(argv[2])

# Read parameter from stdin
stderr.write("Enter q\n")
q = float(stdin.readline())

# Check if q is within bounds
if q_low <= q and q <= q_high:
    density = 1.0 / (q_high - q_low)
    stdout.write("{}\n".format(density))
else:
    stdout.write("0\n")
```

And we test it as follows:

```
$ python prior-pdf.py 0 1
Enter q     # stderr
0.5         # stdin
1.0         # stdout
$ python prior-pdf.py 0 1
Enter q     # stderr
2           # stdin
0           # stdout
```

> Comments were added to show to which device (stdin, stdout or stderr) each
> line was written to.

As expected, the script returns `1.0` if the parameter falls within the domain,
else `0`.

## Perturber

The perturber should read a generation counter `generation_t` and the source
parameter.  In this case, it then draws a perturbed parameter from a normal
distribution centred on the source parameter.  Even though our perturbation
kernel does not depend on the generation counter, we still need to read it in
order to interact correctly with Pakman.  We have implemented the perturber in
`perturber.py` as follows:


```Python
from numpy.random import normal
from sys import argv, stdin, stdout, stderr

# Process arguments
if len(argv) != 2:
    stderr.write("Usage: {} STDEV\n"
            "Perturb given parameter by drawing "
            "from normal distribution\n"
            "centered on the given parameter "
            "and with standard deviation STDEV\n".format(argv[0]))

    exit(1)

stdev = float(argv[1])

# Read generation t and parameter from stdin
stderr.write("Enter t\n")
t = int(stdin.readline())

stderr.write("Enter q\n")
q = float(stdin.readline())

# Print some information
stderr.write("Generation: {}\n".format(t))

# Perturb parameter
q_perturbed = normal(loc=q, scale=stdev)

# Print perturbed parameter
stdout.write("{}\n".format(q_perturbed))
```

We demonstrate its function as follows:

```
$ python perturber.py 0.1
Enter t         # stderr
0               # stdin
Enter q         # stderr
.5              # stdin
Generation: 0   # stderr
0.355533703287  # stdout
$ python perturber.py 0.1
Enter t         # stderr
0               # stdin
Enter q         # stderr
0.5             # stdin
Generation: 0   # stderr
0.51456270659   # stdout
```

## Perturbation_pdf

When evaluating the weight of a new parameter, we need to evaluate the
perturbation kernel centred on each parameter of the previous population.
Hence, we need `N` evaluations per new parameter (where `N` is the population
size), and therefore `N**2` evaluations per generation.  In order to avoid
having to call perturbation_pdf that many times, we let the user executable
return `N` evaluations per execution.  As implemented in `perturbation-pdf.py`:

```Python
from numpy import pi, sqrt, exp
from sys import argv, stdin, stdout, stderr

# Process arguments
if len(argv) != 2:
    stderr.write("Usage: {} STDEV\n"
            "Return probability densities of normal distributions centered \n"
            "on given parameters for the perturbed parameter \n"
            "and with standard deviation STDEV\n".format(argv[0]))

    exit(1)

stdev = float(argv[1])

# Read generation t and perturbed parameter from stdin
stderr.write("Enter t\n")
t = int(stdin.readline())

stderr.write("Enter q_perturbed\n")
q_perturbed = float(stdin.readline())

# Define normal pdf
normal_pdf = lambda mu, x: 1.0 / sqrt(2 * pi * stdev**2) * \
        exp( - (x - mu)**2 / (2.0 * stdev**2))

# Return normal_pdf for every parameter
stderr.write("Enter parameters\n")
q_array = []
for line in stdin:
    q_array.append(float(line))

for q in q_array:
    pdf = normal_pdf(q, q_perturbed)
    stdout.write("{}\n".format(pdf))
```

And we test the script as follows:

```
$ python perturbation-pdf.py 0.1
Enter t             # stderr
0                   # stdin
Enter q_perturbed   # stderr
0.5                 # stdin
Enter parameters    # stderr
0.25                # stdin
0.5                 # stdin
0.75                # stdin + <CTRL-D> + <CTRL-D>
0.175283004936      # stdout
3.98942280401       # stdout
0.175283004936      # stdout
```

> Comments were added to show to which device (stdin, stdout or stderr) each
> line was written to.  Note that we need to give the terminal end-of-file
> signals using \<CTRL-D\>, else the script keeps waiting for input.

# Running the ABC SMC method

With the prior_pdf, perturber, and perturbation_pdf in place, in addition to
the simulator and prior_sampler from [Example: biased coin flip and ABC
rejection](https://github.com/ThomasPak/pakman/wiki/Example:-biased-coin-flip-and-ABC-rejection),
we are now ready to run the ABC SMC method on the biased coin problem.  All the
Python scripts can be found in the directory `build/examples/biased-coin-flip`.

Since we want to use the ABC SMC method, we have to specify the `smc` controller
when calling Pakman.  In addition, we need to specify the user executables
specific to the ABC SMC methods.  Furthermore, we choose the tolerance series
`epsilon0 = 2, epsilon1 = 1, epsilon2 = 0` such that the target tolerance is
`0`.  The example command is then:

```
$ ../../src/pakman serial smc \
    --discard-child-stderr \
    --population-size=10 \
    --epsilons=2,1,0 \
    --parameter-names=q \
    --simulator="python simulator.py heads.txt" \
    --prior-sampler="python prior-sampler.py 0 1" \
    --perturber="python perturber.py 0.3" \
    --prior-pdf="python prior-pdf.py 0 1" \
    --perturbation-pdf="python perturbation-pdf.py 0.3"
q
0.194577975809
0.33860352192
0.140185511767
0.401193271691
0.190937393116
0.382306530976
0.268750572038
0.387192072434
0.324594687632
0.243756807329
```

> Since we are in the directory `build/examples/biased-coin-flip`, the relative
> path to the Pakman executable is `../../src/pakman`.

The script `run-python-abc-smc-serial-example.sh` runs this example, and plots
the results using `plot-histogram.py`, similarly to the ABC rejection method.
We have also implemented an equivalent set of user executables in C++, which
are used in the script `run-cpp-abc-smc-serial-example.sh`.

By default, these scripts will use a population size of 10 and a standard
deviation of 0.3 for the perturbation kernel.  When you call them with the
optional arguments `N` and `s`, they will run ABC SMC with a population size of
`N` and a standard deviation of `s`.  We ran the ABC SMC algorithm for `N =
10000, s = 0.3` and obtained the following histogram.  The histogram closely
follows the analytical posterior, which validates our implementation.

![Biased coin ABC SMC histogram](images/biased-coin-flip-smc-stdev-0.3-histogram.png)

To use ABC SMC with the `mpi` master, follow the example in [Example: biased
coin flip and ABC
rejection](https://github.com/ThomasPak/pakman/wiki/Example:-biased-coin-flip-and-ABC-rejection).
The choice of master and controller is independent, so you can use any
controller with both the `serial` master and the `mpi` master.
