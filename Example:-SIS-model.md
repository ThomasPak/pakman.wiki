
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
continuous-time Markov process.  The following figure shows an example
simulation of how these populations evolve over time.

![SIS trace](images/SIS_trace.png)

## Likelihood

The transition rate matrix for this process, `Q(β, γ)`, is a tridiagonal matrix
that depends only on the parameters `β` and `γ`.  Thus, if we observe `k`
susceptible individuals at time `s`, we can compute the probability
distribution over all possible states for any time `t > s` as `P(t, k, β, γ) =
exp(Q(β, γ)(t - s))K`, where the `k`th element of the column vector `K` is one
and all other elements are zero, and where `exp` is the matrix exponentiation
function.  Thus, if we take the `m`th element of the distribution `P(t, k, β,
γ)`, we obtain the probability that the population has evolved to `m`
susceptible people (i.e. `S(t) = m`), conditional on `S(s) = k`.

We assume that we observe the population at times `t1 = 4, t2 = 8, ..., t10 =
40`.  The data `D` thus consist of the time series `Sobs(t1), Sobs(t2), ...,
Sobs(t10)`.  Using the result in the previous paragraph, we derive the
analytical likelihood as `L(β, γ; D) = p(Sobs(t1), t1 | Sobs(t0), t0; β, γ) *
p(Sobs(t2), t2 | Sobs(t1), t1; β, γ) * ... * p(Sobs(t10), t10 | Sobs(t9), t9;
β, γ)`.

In order to evaluate the analytical likelihood, we used the
[SciPy](https://scipy.org/) function
[`scipy.linalg.expm`](https://docs.scipy.org/doc/scipy-1.3.0/reference/generated/scipy.linalg.expm.html).
Our implementation is found in
`build/examples/sis-model/sis_likelihood.py`.

## Prior distribution

## Data comparison

## Perturbation kernel

# Implementation

## Prior_sampler

## Prior_pdf

## Perturber

## Perturbation_pdf

## Simulator

# Running the ABC rejection method

# Running the ABC SMC method
