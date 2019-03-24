# Interface

This page briefly describes every user-provided component and specifies the format of their input and output.  The input to the components is formatted by Pakman on a line by line basis.  For example, the input to **simulator**,

```
epsilon
parameter
```

is formatted as `epsilon`, *`newline`*, `parameter`, *`newline`*.

Conversely, Pakman expects the output of the components to be formatted in a line by line basis.  For example, the output of **simulator**,

```
simulation_result
```

needs to be formatted as `simulation_result`, *`newline`*.  Omitting any newline, including the newline at the end of the output, will result in errors.

## Simulator

The role of **simulator** is to run a simulation of the model on a given parameter, compare the simulated data with the observed data, and decide whether the parameter was accepted.  The decision to accept or reject the given parameter is done by testing whether the distance between simulated and observed data is below or equal to a given tolerance.

### Input

```
epsilon
parameter
```

### Output

```
simulation_result
```

* If the parameter is accepted, `simulation_result` must be `1`, `accept` or `accepted`.
* If the parameter is rejected, `simulation_result` must be `0`, `reject` or `rejected`.

### Example

TODO: Insert example from guided example.

## Prior_sampler

The role of **prior_sampler** is to sample a parameter from the prior distribution.

### Input

None.

### Output

```
parameter
```

### Example

TODO: Insert example from guided example.

## Perturber

The role of **perturber** is to perturb a given parameter.  The perturbation distribution may depend on the given generation `generation_t`.

### Input

```
generation_t
parameter
```

### Output

```
perturbed_parameter
```

### Example

TODO: Insert example from guided example.

## Prior_pdf

The role of **prior_pdf** is to output the probability density of the prior distribution at a given parameter.

### Input

```
parameter
```

### Output

```
prior_probability_density
```

### Example

TODO: Insert example from guided example.

## Perturbation_pdf

The role of **perturbation_pdf** is to output the probability density at a given parameter of the perturbation distributions centred at each parameter of the current population.  The perturbation distribution may depend on the given generation `generation_t`.

### Input

```
generation_t
perturbed_parameter
parameter_1
parameter_2
...
parameter_N
```

### Output

```
perturbation_probability_density_1
perturbation_probability_density_2
...
perturbation_probability_density_N
```

The probability densities must be formatted as floating-point numbers.

### Example

TODO: Insert example from guided example.

## Generator

The role of **generate** is to output a list of parameter to simulate in the parameter sweep algorithm.

### Input

None.

### Output

```
parameter_1
parameter_2
...
parameter_N
```

### Example

TODO: Insert example from guided example.