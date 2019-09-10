
This example shows how Pakman is used to apply ABC methods to more complex
models than the biased coin example.  Specifically, it demonstrates how to
perform inference on a multidimensional parameter space.  It is recommended
that you go through the biased coin tutorials before starting this tutorial
(see [Example: biased coin flip and ABC
rejection](https://github.com/ThomasPak/pakman/wiki/Example:-biased-coin-flip-and-ABC-rejection)
and [Example: biased coin flip and ABC
SMC](https://github.com/ThomasPak/pakman/wiki/Example:-biased-coin-flip-and-ABC-SMC)).

We first give a brief introduction to the SIS model in [SIS model](#sis-model).
Then, we derive its analytical likelihood in [Likelihood](#likelihood).  In
order to perform Bayesian inference, we define the prior distribution, distance
function and perturbation kernel in [Prior distribution](#prior-distribution),
[Data comparison](#data-comparison), and [Perturbation
kernel](#perturbation-kernel), respectively.

We then implement the corresponding user executables for Pakman in
[Implementation](#implementation).  These user executables are then used to run
the ABC rejection method and the ABC SMC method in [Running the ABC rejection
method](#running-the-abc-rejection-method) and [Running the ABC SMC
method](#running-the-abc-smc-method), respectively.

All the example code can be found in the directory `build/examples/sis-model`,
where `build` is the **build directory**, and you are encouraged to try out the
terminal commands as you go through the example.  Throughout the tutorial, we
assume that the current directory is `build/examples/sis-model`.

# SIS model

The SIS model is a dynamic model for modelling the spread of an infectious
disease that confers no immunity to the host after recovery.  Representing
susceptible individuals by `S` and infected individuals by `I`, the SIS model
is given by

![SIS reactions](images/sis-reactions.png)

where `β` and `γ` are the contact rate and the recovery rate, respectively.
The first reaction represents infection of a susceptible individual by an
infected individual and the second reaction describes the recovery of an
infected individual.

We assume that there are initially 100 susceptible individuals and one infected
individual and we model the evolution of the system as a discrete-state
continuous-time Markov process.  We use the [Gillespie
algorithm](https://en.wikipedia.org/wiki/Gillespie_algorithm) to compute
statistically correct realisations of this Markov process.  The following
figure shows an example simulation of how these populations evolve over time.

![SIS trace](images/SIS_trace.png)

To plot SIS traces like the figure above, we have provided the script
`make-sis-trace.sh`.  This script runs a simulation of the SIS model, saves the
trace and plots the results.

```
$ ./make-sis-trace.sh
Trace saved in S_trace.txt
Trace plot saved in SIS_trace.png
```

## Likelihood

The transition rate matrix for this Markov process, `Q(β, γ)`, is a tridiagonal
matrix that depends only on the parameters `β` and `γ`.  The dimension of `Q(β,
γ)` is the number of all possible discrete states.  In our case, the states
range from the population being free of disease (`S = 0`), to everyone being
infected (`S = 101`).  There are therefore 102 possible states and `Q(β, γ)` is
a 102-by-102 matrix.

Thus, if we observe `k` susceptible individuals at time `s`, we can compute the
probability distribution over all possible states for any time `t > s` as `P(t,
k, β, γ) = exp(Q(β, γ)(t - s))K`, where the `k + 1`th element of the column
vector `K` is one and all other elements are zero, and where `exp` is the
matrix exponentiation function (we consider the `k + 1`th element, because the
first element of `K` corresponds to the state `S = 0`, not `S = 1`).
Furthermore, taking the `m + 1`th element of the distribution `P(t, k, β, γ)`,
we obtain the probability that the population has evolved to `m` susceptible
people (i.e.  `S(t) = m`), conditional on `S(s) = k`.

We assume that we observe the population at times `t1 = 4, t2 = 8, ..., t10 =
40`.  The data `D0` thus consist of the time series `S0(t1), S0(t2), ...,
S0(t10)`.  Using the result in the previous paragraph, we derive the analytical
likelihood as `L(β, γ; D) = p(S0(t1), t1 | S0(t0), t0; β, γ) * p(S0(t2), t2 |
S0(t1), t1; β, γ) * ... * p(S0(t10), t10 | S0(t9), t9; β, γ)`.

In order to evaluate the analytical likelihood, we used the
[SciPy](https://scipy.org/) function
[`scipy.linalg.expm`](https://docs.scipy.org/doc/scipy-1.3.0/reference/generated/scipy.linalg.expm.html).
Our implementation is found in
`build/examples/sis-model/sis_likelihood.py`.

## Prior distribution

Since we have a two-dimensional parameter space, we need to define a joint
prior distribution over `β` and `γ`.  To keep things simple, we consider `β`
and `γ` independent random variables and define a prior distribution on each
parameter separately.  We choose the uniform distribution over the domain `[0,
0.06]` for `β` and the uniform distribution over the domain `[0, 2]` for `γ`.

Because we consider `β` and `γ` independent variables, we compute the joint
prior probability density by calculating the prior probability densities for
each parameter individually and multiplying them together.

## Data comparison

The simulated data `D*` is the simulated time series `S*(t1), S*(t2), ...,
S*(t10)`.  We define the distance function between observed and simulated data
as the square root of the sum of squared errors: `d(D0, D*) = sqrt((S0(t1) -
S*(t1))^2 + (S0(t2) - S*(t2))^2 + ... + (S0(t10) - S*(t10))^2)`.

## Perturbation kernel

As in the prior distribution, a multidimensional parameter space requires a
joint distribution for the perturbation kernel.  We choose to perturb `β` and
`γ` independently, each by a normal distribution centered on the source
parameter.  The standard deviations used to perturb `β` and `γ` are `0.006` and
`0.2`, respectively.

Because we perturb `β` and `γ` independently, we obtain the joint perturbation
probability density by calculating the probability densities for each parameter
individually and multiplying them together.

# Implementation

## Prior_sampler

As opposed to the biased coin example, the prior_sampler for the SIS model
draws from two independent uniform distributions and outputs two parameters.
These parameters are written to the same line and are separated by a space to
indicate that they are two parameters that make up one parameter vector.  This
is implemented in the Python script `prior-sampler.py` as follows:

```Python
from numpy.random import uniform
from sys import argv, stdout, stderr

# Process arguments
if len(argv) != 5:
    stderr.write("Usage: {} BETA_LOW BETA_HIGH GAMMA_LOW GAMMA_HIGH\n"
            "Sample from two uniform distributions; one with lower bound\n"
            "BETA_LOW and upper bound BETA_HIGH, and one with lower bound\n"
            "GAMMA_LOW and upper bound GAMMA_HIGH.\n".format(argv[0]))

    exit(1)

beta_low = float(argv[1])
beta_high = float(argv[2])
gamma_low = float(argv[3])
gamma_high = float(argv[4])

# Sample from uniform distribution for beta
beta_sampled = uniform(low=beta_low, high=beta_high)

# Sample from uniform distribution for gamma
gamma_sampled = uniform(low=gamma_low, high=gamma_high)

# Print sampled parameters
stdout.write("{} {}\n".format(beta_sampled, gamma_sampled))
```

We test the Python script as follows:

```
$ python prior-sampler.py
Usage: prior-sampler.py BETA_LOW BETA_HIGH GAMMA_LOW GAMMA_HIGH
Sample from two uniform distributions; one with lower bound
BETA_LOW and upper bound BETA_HIGH, and one with lower bound
GAMMA_LOW and upper bound GAMMA_HIGH.
$ python prior-sampler.py 0 0.06 0 2
0.00288758949225 0.818143398066
```

## Prior_pdf

Conversely, the user executable prior_pdf now expects to receive one parameter
vector, composed of two parameter components, on a single input line.  The
probability density is a scalar value however, so it will return only a single
number.  This is implemented in the Python script `prior-pdf.py` as follows:

```Python
from sys import argv, stdin, stdout, stderr

# Process arguments
if len(argv) != 5:
    stderr.write("Usage: {} BETA_LOW BETA_HIGH GAMMA_LOW GAMMA_HIGH\n"
            "Return probability density of prior distribution with\n"
            "uniformly distributed beta with lower bound BETA_LOW and upper BETA_HIGH,\n"
            "and uniformly distributed gamma with lower bound GAMMA_LOW and upper GAMMA_HIGH,\n"
            "for given parameter\n".format(argv[0]))

    exit(1)

beta_low = float(argv[1])
beta_high = float(argv[2])
gamma_low = float(argv[3])
gamma_high = float(argv[4])

# Read parameter from stdin
stderr.write("Enter beta and gamma\n")
beta, gamma = [ float(num) for num in stdin.readline().split() ]

# Check if beta, gamma is within bounds
if beta_low <= beta and beta <= beta_high \
        and gamma_low <= gamma and gamma <= gamma_high:
            density = 1.0 / (beta_high - beta_low) / (gamma_high - gamma_low)
            stdout.write("{}\n".format(density))
else:
    stdout.write("0\n")
```

We test the Python script as follows:

```
$ python prior-pdf.py
Usage: /home/thomas/pakman/examples/sis-model/prior-pdf.py BETA_LOW BETA_HIGH GAMMA_LOW GAMMA_HIGH
Return probability density of prior distribution with
uniformly distributed beta with lower bound BETA_LOW and upper BETA_HIGH,
and uniformly distributed gamma with lower bound GAMMA_LOW and upper GAMMA_HIGH,
for given parameter
$ python prior-pdf.py 0 0.06 0 2
Enter beta and gamma    # stderr
0.03 1                  # stdin
8.333333333333334       # stdout
$ python prior-pdf.py 0 0.06 0 2
Enter beta and gamma    # stderr
0.07 3                  # stdin
0                       # stdout
```

> Comments were added to show to which device (stdin, stdout or stderr) each
> line was written to.

As expected, the script returns a nonzero probability density if the parameter
vector falls within the domain, and `0` otherwise.

## Perturber

After reading in the generation counter `generation_t`, the perturber accepts a
source parameter vector (composed of `β` and `γ`).  The two components are
perturbed separately, but returned as a single parameter vector.  This is implemented
in `perturber.py` as follows:

```Python
from numpy.random import normal
from sys import argv, stdin, stdout, stderr

# Process arguments
if len(argv) != 3:
    stderr.write("Usage: {} STDEV1 STDEV2\n"
            "Perturb two parameters by drawing "
            "from normal distributions\n"
            "centered on the given parameters "
            "and with standard deviations\n"
            "STDEV1 and STDEV2, respectively.\n".format(argv[0]))

    exit(1)

stdev1 = float(argv[1])
stdev2 = float(argv[2])

# Read generation t and parameter from stdin
stderr.write("Enter t\n")
t = int(stdin.readline())

stderr.write("Enter beta and gamma\n")
beta, gamma = [ float(num) for num in stdin.readline().split() ]

# Print some information
stderr.write("Generation: {}\n".format(t))

# Perturb parameter
beta_perturbed = normal(loc=beta, scale=stdev1)
gamma_perturbed = normal(loc=gamma, scale=stdev2)

# Print perturbed parameter
stdout.write("{} {}\n".format(beta_perturbed, gamma_perturbed))
```

We test this Python script as follows:

```
$ python perturber.py
Usage: perturber.py STDEV1 STDEV2
Perturb two parameters by drawing from normal distributions
centered on the given parameters and with standard deviations
STDEV1 and STDEV2, respectively.
$ python perturber.py 0.006 0.2
Enter t                                 # stderr
0                                       # stdin
Enter beta and gamma                    # stderr
0.03 1                                  # stdin
Generation: 0                           # stderr
0.03922182880532897 1.038393447422634   # stdout
$ python perturber.py 0.006 0.2
Enter t                                 # stderr
0                                       # stdin
Enter beta and gamma                    # stderr
0.03 1                                  # stdin
Generation: 0                           # stderr
0.040789310853273655 1.0843037733012426 # stdout
```

> Comments were added to show to which device (stdin, stdout or stderr) each
> line was written to.

## Perturbation_pdf

As in biased coin example, the user executable perturbation_pdf reads in a list
of parameter vectors.  In this case each line contains a parameter vector
consisting of two components.  The perturbation probability density is
calculated for each component separately, because the components were perturbed
independently.  The final joint probability density is the product of these
probability densities.  This is implemented in the Python script
`perturbation-pdf.py` as follows:

```Python
from numpy import pi, sqrt, exp
from sys import argv, stdin, stdout, stderr

# Process arguments
if len(argv) != 3:
    stderr.write("Usage: {} STDEV1 STDEV2\n"
            "Return probability densities of joint normal distributions centered \n"
            "on given parameters for the perturbed parameter \n"
            "and with standard deviations STDEV1 and STDEV2\n".format(argv[0]))

    exit(1)

stdev1 = float(argv[1])
stdev2 = float(argv[2])

# Read generation t and perturbed parameter from stdin
stderr.write("Enter t\n")
t = int(stdin.readline())

stderr.write("Enter beta_perturbed and gamma_perturbed\n")
beta_perturbed, gamma_perturbed = \
        [ float(num) for num in stdin.readline().split() ]

# Define normal pdf
normal_pdf = lambda mu, stdev, x: 1.0 / sqrt(2 * pi * stdev**2) * \
        exp( - (x - mu)**2 / (2.0 * stdev**2))

# Return normal_pdf for every parameter
stderr.write("Enter parameters\n")
beta_array = []
gamma_array = []
for line in stdin:
    beta, gamma = [ float(num) for num in line.split() ]
    beta_array.append(beta)
    gamma_array.append(gamma)

for beta, gamma in zip(beta_array, gamma_array):
    pdf1 = normal_pdf(beta, stdev1, beta_perturbed)
    pdf2 = normal_pdf(gamma, stdev2, gamma_perturbed)
    pdf = pdf1 * pdf2
    stdout.write("{}\n".format(pdf))
```
 We test this Python script as follows:

```
$ python perturbation-pdf.py
Usage: perturbation-pdf.py STDEV1 STDEV2
Return probability densities of joint normal distributions centered
on given parameters for the perturbed parameter
and with standard deviations STDEV1 and STDEV2
$ python perturbation-pdf.py 0.006 0.2
Enter t                                     # stderr
0                                           # stdin
Enter beta_perturbed and gamma_perturbed    # stderr
0.03 1                                      # stdin
Enter parameters                            # stderr
0.01 0.1                                    # stdin
0.03 1                                      # stdin
0.05 1.9                                    # stdin
2.0542823492779302e-05                      # stdout
132.62911924324612                          # stdout
2.0542823492779248e-05                      # stdout
```

> Comments were added to show to which device (stdin, stdout or stderr) each
> line was written to.  Note that we need to give the terminal end-of-file
> signal using \<CTRL-D\>, else the script keeps waiting for input.

## Simulator

Since the SIS model is significantly more complex than the biased coin example,
we encapsulated the task of simulation and data comparison into the Python
functions `run_SIS_simulation()` and `distance()`, respectively.  We discuss
these functions separately before showing how the final SIS simulator is
implemented in `simulator.py`.

We let `beta` and `gamma` represent `β` and `γ`, respectively, and denote the
initial number of suceptible and infected individuals by `S0` and `I0`,
respectively.  Also, `tend` is the duration of the simulation and `Nobs` is the
number of observations made in that time.  The Python function
`run_SIS_simulation()` that runs the Gillespie algorithm to simulate the SIS
model is implemented as follows:

```Python
def run_SIS_simulation(beta, gamma, S0, I0, tend, Nobs):

    # Initialize arrays
    t = [0.0]
    S = [S0]
    I = [I0]

    # Run Gillespie algorithm
    while t[-1] <= tend:

        # If I == 0, the total propensity will be zero and no more reactions
        # can occur
        if I[-1] == 0:
            break

        # Sample two uniformly distributed variables
        r1, r2 = uniform(size=2)

        # Compute propensities
        a1 = beta * S[-1] * I[-1]
        a2 = gamma * I[-1]
        a0 = a1 + a2

        # Compute waiting time
        twait = 1.0 / a0 * log(1.0 / r1)
        t.append(t[-1] + twait)

        # Choose reaction
        if r2 * a0 < a1:
            # S + I --> 2I
            S.append(S[-1] - 1)
            I.append(I[-1] + 1)
        else:
            S.append(S[-1] + 1)
            I.append(I[-1] - 1)
```

After running the Gillespie algorithm, we sample the number of susceptible
people at the observation time points and return the simulated data:

```Python
    # Extract S at desired time points
    S_sim = []
    dt = tend / Nobs
    tnow = dt

    S_idx = 0
    t_idx = 0

    while len(S_sim) < Nobs:
        # If end of array has been reached, break out of loop
        if t_idx + 1 == len(t):
            break

        # Check if current time point is between t[t_idx] and t[t_idx + 1]
        if t[t_idx] < tnow and tnow <= t[t_idx + 1]:
            S_sim.append(S[S_idx])
            tnow += dt
        else:
            t_idx += 1
            S_idx += 1

    # Fill in remaining entries
    S_sim += [ S[-1] for i in range(Nobs - len(S_sim)) ]

    return S_sim
```

The distance function `distance()` is implemented as follows:

```Python
def distance(S_obs, S_sim):
    return sqrt(sum((obs - sim)**2 for obs, sim in zip(S_obs, S_sim)))
```

The simulator is then implemented in  `simulator.py` as follows (the
definitions of the `run_SIS_simulation()` and `distance()` functions were
omitted for brevity):

```Python
from numpy.random import uniform
from numpy import log, sqrt
from sys import argv, stdin, stdout, stderr

# Process arguments
if len(argv) < 6:
    stderr.write("Usage: {} S0 I0 TEND NOBS DATAFILE\n"
            "Read S and I counts from DATAFILE, "
            "epsilon and parameters beta and gamma from stdin,\n"
            "run simulation and output whether "
            "parameter is accepted or rejected\n".format(argv[0]))

    exit(1)

S0 = int(argv[1])
I0 = int(argv[2])
tend = float(argv[3])
Nobs = int(argv[4])

datafile = argv[5]

# Read epsilon and q from stdin
stderr.write("Enter epsilon\n");
epsilon = int(stdin.readline())

stderr.write("Enter beta and gamma\n");
beta, gamma = [ float(num) for num in stdin.readline().split() ]

# Read datafile into array of S counts
S_obs = []
with open(datafile, 'r') as dfile:
    for line in dfile:
        S_obs.append(int(line))

# Run simulation
S_sim = run_SIS_simulation(beta, gamma, S0, I0, tend, Nobs)

# Compute distance
dist = distance(S_obs, S_sim)

# Print some information
stderr.write("Observed S: {}\n".format(S_obs))
stderr.write("Simulated S: {}\n".format(S_sim))
stderr.write("L2 difference: {}\n".format(dist))

# If absolute difference is less or equal than epsilon, accept, else reject.
if dist <= epsilon:
    stdout.write("accept\n")
else:
    stdout.write("reject\n")
```

We test the script `simulator.py` as follows:

```
$ python simulator.py
Usage: simulator.py S0 I0 TEND NOBS DATAFILE
Read S and I counts from DATAFILE, epsilon and parameters beta and gamma from stdin,
run simulation and output whether parameter is accepted or rejected
```

Similarly to the biased coin flip example, the simulator requires a data file,
specified in the command-line arguments, containing the observed data.  We
generated synthetic data with the parameters `β = 0.003` and `γ = 0.1` to serve
as our observed data, and saved them in the file `S_data.txt`.

```
$ cat S_data.txt
98
95
87
74
59
44
35
39
32
38
$ python simulator.py 100 1 40 10 S_data.txt
Enter epsilon                                           # stderr
0                                                       # stdin
Enter beta and gamma                                    # stderr
0.003 0.1                                               # stdin
Observed S: [98, 95, 87, 74, 59, 44, 35, 39, 32, 38]    # stderr
Simulated S: [98, 87, 71, 58, 56, 44, 39, 40, 39, 31]   # stderr
L2 difference: 26.457513110645905                       # stderr
reject                                                  # stdout
```

> Comments were added to show to which device (stdin, stdout or stderr) each
> line was written to.

# Running the ABC rejection method

Putting everything together, the command to run Pakman with the `serial` master
and `rejection` controller on the SIS model with a tolerance of 75 is as follows:

```
$ ../../src/pakman serial rejection \
    --discard-child-stderr \
    --number-accept=10 \
    --epsilon=75 \
    --parameter-names=beta,gamma \
    --simulator="python simulator.py 100 1 40 10 S_data.txt" \
    --prior-sampler="python prior-sampler.py 0 0.06 0 2"
beta,gamma
0.00641621844445,0.374312066015
0.0109599724994,0.732783947446
0.0272597433994,1.34894210434
0.0257602230033,1.21424307506
0.00616684525594,0.165643366869
0.0370692285816,1.83653934207
0.0355401932351,1.86045133535
0.0344779901553,1.9147311011
0.0103012808202,0.513343620904
0.0286314013537,1.87137300378
```

> Since we are in the directory `build/examples/sis-model`, the relative
> path to the Pakman executable is `../../src/pakman`.

Note that we need to provide a comma-separated list of parameter names, one for
each component of the parameter vector.  These parameter names are then used in
the header of the Pakman output.  In addition, in the output the parameter
vectors are printed line by line and within each line the parameter components
are separated with commas.

The Python scripts for this example can be found in the directory
`build/examples/sis-model`.  The script
`run-python-abc-rejection-serial-example.sh` will run the above command and
save the accepted parameters in a text file.  The accepted parameters are then
plotted in a histogram, alongside the analytical solution.  We implemented the
plotting code with the Python script `plot-histogram.py`, also in
`build/examples/sis-model`.

In addition, an equivalent set of user executables was written in C++ that
performs the same tasks, also located in `build/examples/sis-model`.  They can
be similarly tested by executing `run-cpp-abc-rejection-serial-example.sh`.

By default, these scripts will only generate 10 accepted parameters.  When you
call them with an optional integer argument `N`, they will run ABC rejection
until `N` accepted parameters have been obtained.  We ran the ABC rejection
algorithm for `N = 10000` and obtained the following histogram.

![SIS model ABC rejection histogram](images/sis-rejection-histogram.png)

The figures show that the approximate posterior and analytical posterior are
very different.  This is because the chosen tolerance of 75 is relatively
large.  Even with a large tolerance however, we note that we only achieve an
acceptance rate of 2.50%.

The reason for the small acceptance rate is that there is a large discrepancy
between the prior and approximate posterior distribution.  Only a narrow slice
through parameter space has a significant posterior density, so all parameters
sampled outside of this slice are rejected.

As we decrease the tolerance, we expect this slice to become even narrower,
eventually matching the analytical posterior as the tolerance approaches zero.
However, because the posterior density will then be concentrated in an even
smaller region, the acceptance rate will diminish accordingly and the ABC
rejection method will become impractically inefficient.

To use ABC rejection with the `mpi` master, follow the example in [Example:
biased coin flip and ABC
rejection](https://github.com/ThomasPak/pakman/wiki/Example:-biased-coin-flip-and-ABC-rejection).
The choice of master and controller is independent, so you can use any
controller with both the `serial` master and the `mpi` master.

# Running the ABC SMC method

The command to run Pakman with the `serial` master and `smc` controller on the
SIS model with a tolerance series of `75, 70, ..., 35` is as follows:

```
$ ../../src/pakman serial smc \
    --discard-child-stderr \
    --population-size=10 \
    --epsilon=75,70,65,60,55,50,45,40,35 \
    --parameter-names=beta,gamma \
    --simulator="python simulator.py 100 1 40 10 S_data.txt" \
    --prior-sampler="python prior-sampler.py 0 0.06 0 2" \
    --perturber="python perturber.py 0.006 0.2" \
    --prior-pdf="python prior-pdf.py 0 0.06 0 2" \
    --perturbation-pdf="python perturbation-pdf.py 0.006 0.2"
beta,gamma
0.0028122644078366751,0.057962790808343212
0.0022535246548511289,0.036860001793463271
0.0027042280257998396,0.062877182948033544
0.0022925277022066998,0.046951272141728284
0.0059726281735692369,0.2480921205039528
0.0050987432690141731,0.14731024860891806
0.0041380089428690618,0.14340383905937104
0.0033258440448476279,0.10047110680163816
0.005368186947666163,0.28622718880025555
0.0021363833477543344,0.049778768916003413
```

> Since we are in the directory `build/examples/sis-model`, the relative
> path to the Pakman executable is `../../src/pakman`.

The script `run-python-abc-smc-serial-example.sh` runs this example, and plots
the results using `plot-histogram.py`, similarly to the ABC rejection method.
We have also implemented an equivalent set of user executables in C++, which
are used in the script `run-cpp-abc-smc-serial-example.sh`.

By default, these scripts will use a population size of 10.  When you call them with the
optional argument `N`, they will run ABC SMC with a population size of
`N`.  We ran the ABC SMC algorithm for `N =
10000` and obtained the following histogram.

![SIS model ABC SMC histogram](images/sis-abc-smc-histogram.png)

Even though the distributions do not match perfectly, with a target tolerance
of 35, the approximate posterior distribution shows much more overlap with the
analytical posterior than for a tolerance of 75.  The posterior samples are now
concentrated in a much smaller region than before.  Moreover, because the ABC
SMC method gradually evolves a population of parameters to the target
distribution, the acceptance rate at each generation remained relatively
consistent.  Hence, the ABC SMC method performed much better than the ABC
rejection method.

To use ABC SMC with the `mpi` master, follow the example in [Example: biased
coin flip and ABC
rejection](https://github.com/ThomasPak/pakman/wiki/Example:-biased-coin-flip-and-ABC-rejection).
The choice of master and controller is independent, so you can use any
controller with both the `serial` master and the `mpi` master.
