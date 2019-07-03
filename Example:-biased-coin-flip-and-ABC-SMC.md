This example will show you how to apply the ABC sequential Monte Carlo (SMC)
method to the biased coin problem with Pakman.  The tutorial expands on
[Example: biased coin flip and ABC
rejection](https://github.com/ThomasPak/pakman/wiki/Example:-biased-coin-flip-and-ABC-rejection)
and assumes that you have already gone through the ABC rejection example.

# ABC SMC method

Even after parallelisation, the ABC rejection method can be very
time-consuming.  This is especially the case when the prior distribution is
very different from the posterior distribution.  In this scenario, most
candidate parameters will not get accepted and thus a lot of computational
resources will effectively be wasted.
