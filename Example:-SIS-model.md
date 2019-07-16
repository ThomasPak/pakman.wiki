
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
