This page briefly describes every user-provided component and specifies the
format of their input and output.  The input to the components is formatted by
Pakman on a line by line basis.  For example, the input to **simulator**,

```
epsilon
parameter
```

is formatted as `epsilon`, *`newline`*, `parameter`, *`newline`*.

Conversely, Pakman parses the output of components on a line by line basis.
For example, the output of **simulator**,

```
simulation_result
```

must be formatted as `simulation_result`, *`newline`*.  Omitting any newline,
including the newline of the last line, will result in errors.

### Table of contents:

* [Simulator](#simulator)
* [Prior_sampler](#prior_sampler)
* [Perturber](#perturber)
* [Prior_pdf](#prior_pdf)
* [Perturbation_pdf](#perturbation_pdf)
* [Generator](#generator)

# Simulator

The role of **simulator** is to run a simulation of the model on a given
parameter, compare the simulated data with the observed data, and decide
whether the parameter was accepted.  The decision to accept or reject the given
parameter is done by testing whether the distance between simulated and
observed data is below or equal to a given tolerance.

## Input

```
epsilon
parameter
```

## Output

```
simulation_result
```

* If the parameter is accepted, `simulation_result` must be `1`, `accept` or
  `accepted`.
* If the parameter is rejected, `simulation_result` must be `0`, `reject` or
  `rejected`.

## Example

Taken from [Example: biased coin flip and ABC
rejection](https://github.com/ThomasPak/pakman/wiki/Example:-biased-coin-flip-and-ABC-rejection).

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

# Prior_sampler

The role of **prior_sampler** is to sample a parameter from the prior distribution.

## Input

None.

## Output

```
parameter
```

## Example

Taken from [Example: biased coin flip and ABC
rejection](https://github.com/ThomasPak/pakman/wiki/Example:-biased-coin-flip-and-ABC-rejection).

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

# Perturber

The role of **perturber** is to perturb a given parameter.  The perturbation
distribution may depend on the given generation `generation_t`.

## Input

```
generation_t
parameter
```

## Output

```
perturbed_parameter
```

## Example

Taken from [Example: biased coin flip and ABC
SMC](https://github.com/ThomasPak/pakman/wiki/Example:-biased-coin-flip-and-ABC-smc).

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

# Prior_pdf

The role of **prior_pdf** is to output the probability density of the prior
distribution at a given parameter.

## Input

```
parameter
```

## Output

```
prior_probability_density
```

The probability density must be formatted as a floating-point number.

## Example

Taken from [Example: biased coin flip and ABC
SMC](https://github.com/ThomasPak/pakman/wiki/Example:-biased-coin-flip-and-ABC-smc).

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

# Perturbation_pdf

The role of **perturbation_pdf** is to output the probability density at a
given parameter of the perturbation distributions centred at each parameter of
the current population.  The perturbation distribution may depend on the given
generation `generation_t`.

## Input

```
generation_t
perturbed_parameter
parameter_1
parameter_2
...
parameter_N
```

## Output

```
perturbation_probability_density_1
perturbation_probability_density_2
...
perturbation_probability_density_N
```

The probability densities must be formatted as floating-point numbers.

## Example

Taken from [Example: biased coin flip and ABC
SMC](https://github.com/ThomasPak/pakman/wiki/Example:-biased-coin-flip-and-ABC-smc).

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

# Generator

The role of **generate** is to output a list of parameters to simulate in the
parameter sweep algorithm.

## Input

None.

## Output

```
parameter_1
parameter_2
...
parameter_N
```

## Example

```Python
import numpy as np
from sys import argv, stdout, stderr

# Process arguments
if len(argv) != 4:
    stderr.write("Usage: {} P_LOW P_HIGH N\n"
            "Print N equidistant points between "
            "P_LOW and P_HIGH (inclusively).\n".format(argv[0]))
    exit(1)

p_low = float(argv[1])
p_high = float(argv[2])
N = int(argv[3])

# Generate parameter values
p_array = np.linspace(p_low, p_high, N)

# Print parameter values
for p in p_array:
    stdout.write("{}\n".format(p))
```
