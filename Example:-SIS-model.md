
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
order to perform Bayesian inference, we define the prior distribution, data
distance function and perturbation kernel in [Prior
distribution](#prior-distribution), [Data comparison](#data-comparison), and
[Perturbation kernel](#perturbation-kernel), respectively.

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
