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
similar so that the acceptance rate at each generation is significantly higher
than in the ABC rejection method, resulting in a lower number of simulations
required overall.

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
In addition, the ABC SMC method requires the definition of a **perturber**.

## Perturber

At every generation in the ABC SMC method, populations from the previous
population are "perturbed" to obtain candidate parameters for the next
population.  The perturbed parameter is sampled according to a perturbation
kernel that explores the local environment of the source parameter in parameter
space.  In this example, we sample from a normal distribution that is centred
on the source parameter with a standard deviation of `0.1`.

We have used a constant perturbation kernel, but in the general case the
perturbation kernel may be different at each generation.
