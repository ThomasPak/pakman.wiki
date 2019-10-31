This page is a guide to Pakman's command-line interface and documents all of
the required and optional arguments that Pakman accepts.

The general usage of Pakman is given by the command `pakman --help`:

```
$ pakman --help
Usage: pakman <master> <controller> <required args>... [optional args]...
...
```

The *master* argument controls how simulations are executed; the `serial`
master runs all simulations sequentially, while the `mpi` master parallelises
instances of the simulator using MPI.

The *controller* argument controls which simulations are executed based on a
chosen inference algorithm.  For example, the `rejection` controller samples
parameters to simulate according to the ABC rejection algorithm.

The choices of master and controller are independent.  Moreover, the required
and optional arguments that Pakman accepts depends on the master and
controller.  Each master and controller has its own help message with a
description of its arguments.  These help messages are invoked using the
following commands:

```
$ pakman <master> --help
$ pakman <controller> --help
$ pakman <master> <controller> --help
```

In addition, Pakman has a set of general options that apply regardless of the
master and controller used.  They are also given by the command `pakman
--help`:

```
$ pakman --help
Usage: pakman <master> <controller> <required args>... [optional args]...

General options:
  -h, --help                    show help message
  -i, --ignore-errors           ignore nonzero return code from simulator
  -d, --discard-child-stderr    discard stderr from child processes
  -v, --verbosity=level         set verbosity level to debug/info/off
                                (default info)
  -o, --output-file             set output file (default stdout)
...
```

The rest of this page contains the help messages for all the masters and
controllers that are implemented in Pakman.

### Table of contents:

- [Masters](#masters)
  - [`serial`](#serial)
  - [`mpi`](#mpi)
- [Controllers](#controllers)
  - [`sweep`](#sweep)
  - [`rejection`](#rejection)
  - [`smc`](#smc)

# Masters

## `serial`


```
$ pakman serial --help
...
* Help message for 'serial' master *

Description:
  When using a serial master, pakman executes simulations sequentially.  It is
  assumed that the simulator is a standard simulator, which means that it
  communicates with pakman through its stdin and stdout.
```

## `mpi`

```
$ pakman mpi --help
...
* Help message for 'mpi' master *

Description:
  The MPI master parallelizes instances of the simulator, also called
  "workers", across all launched MPI processes.  This means that every MPI
  process is responsible for spawning workers.  The correspondence between
  workers and MPI processes is one-to-one; launching N MPI processes results in
  N workers running in parallel.

  If no optional arguments are given, the simulator is, by default, assumed to
  be a standard simulator, which means that it communicates with pakman
  through its stdin and stdout.

  If the optional argument --mpi-simulator is given, the simulator is assumed
  to communicate with pakman through MPI.  The MPI simulator must then be
  written with the header pakman_mpi_worker.h or PakmanMPIWorker.hpp.

  In order to maximize the number of CPU cycles devoted to the workers, the MPI
  master is implemented using an event loop.  The time spent sleeping at each
  iteration of the event loop can be adjusted using the optional argument
  --main-timeout.

  When a worker needs to be shut down, for example when the algorithm has
  finished, pakman first sends SIGTERM to the worker.  If the worker has not
  exited after a fixed amount of time, it is killed by sending the SIGKILL
  signal.  The amount of time between sending SIGTERM and SIGKILL can be
  changed using the optional argument --kill-timeout.  This is only meaningful
  for standard simulators because the MPI standard does not support signals for
  processes that are spawned using MPI functions.

  Some MPI implementations do not automatically spawn dynamic MPI processes on
  the same host as the spawning MPI process.  The flag --force-host-spawn tries
  to enforce spawning dynamic MPI processes on the same host by setting the
  "host" key in MPI_Info to the same host as the spawning MPI process.

MPI master options:
  -m, --mpi-simulator          simulator is spawned using MPI
  -f, --force-host-spawn       force MPI simulator to spawn on same host
                               as manager (requires -m option)
  -t, --main-timeout=TIME      sleep for TIME ms in event loop (default 1)
  -k, --kill-timeout=TIME      wait for TIME ms before sending SIGKILL
                               (default 100)
```

# Controllers

## `sweep`

```
$ pakman sweep --help
...
* Help message for 'sweep' controller *

Description:
  The sweep method interprets the stdout of 'generator' as newline-separated
  list of parameters and runs 'simulator' on each of them.

  Upon completion, the controller outputs the parameter names, followed by
  newline-separated list of simulated parameters.

Required arguments:
  -P, --parameter-names=NAMES   NAMES is a comma-separated list of
                                parameter names
  -S, --simulator=CMD           CMD is simulator command
  -G, --generator=CMD           CMD is generator command
```

## `rejection`

```
$ pakman rejection --help
...
* Help message for 'rejection' controller *

Description:
  The ABC rejection method samples candidate parameters from the stdout of
  'prior_sampler'.  For every candidate parameter, 'simulator' is invoked and
  given two lines as its input; the first line contains 'epsilon' and the
  second line contains the candidate parameter.

  The output of 'simulator' indicates whether the parameter was accepted or
  rejected; an output of '0', 'reject' or 'rejected' means that the parameter
  was rejected and an output of '1', 'accept' or 'accepted' means that the
  parameter was accepted.

  Upon completion, the controller outputs the parameter names, followed by
  newline-separated list of accepted parameters.

Required arguments:
  -N, --number-accept=NUM       NUM is number of parameters to accept
  -E, --epsilon=EPS             EPS is the tolerance passed to 'simulator'
  -P, --parameter-names=NAMES   NAMES is a comma-separated list of
                                parameter names
  -S, --simulator=CMD           CMD is simulator command
  -R, --prior-sampler=CMD       CMD is prior_sampler command
```

## `smc`

```
$ pakman smc --help
...
* Help message for 'smc' controller *

Description:
  The ABC sequential Monte Carlo (SMC) method evolves a population of
  parameters through multiple generations to an approximate posterior
  distribution, with epsilon decreasing at each generation.  The generations
  are numbered starting from 0.

  The sequence of epsilon values is given by the comma-separated list
  'epsilons'.  The number of values in 'epsilons' determines the number of
  generations.

  The first generation of candidate parameters is obtained from the stdout of
  'prior_sampler'.

  In subsequent generations, candidate parameters are sampled by perturbing a
  parameter from the previous generation with 'perturber'.  'perturber' accepts
  two lines as its input; the first line contains the current generation 't'
  and the second line contains the parameter to be perturbed.

  The parameter to be perturbed is sampled from the previous generation with
  weights that are calculated using 'prior_pdf' and 'perturbation_pdf'.
  'prior_pdf' accepts a parameter on its stdin and returns the corresponding
  prior probability density on its stdout.

  'perturbation_pdf' accepts at least two lines on its stdin, containing the
  current generation 't' and the perturbed parameter, respectively.  This is
  then followed by an arbitrary number of parameters, each on a separate line.
  For every parameter from the third line onwards, 'perturbation_pdf' outputs
  on its stdout the corresponding probability density for reaching the
  perturbed parameter by perturbing the given parameter.

  For every candidate parameter, 'simulator' is invoked and given two lines as
  its input; the first line contains the current epsilon value and the second
  line contains the candidate parameter.

  The output of 'simulator' indicates whether the parameter was accepted or
  rejected; an output of '0', 'reject' or 'rejected' means that the parameter
  was rejected and an output of '1', 'accept' or 'accepted' means that the
  parameter was accepted.

  Upon completion, the controller outputs the parameter names, followed by
  newline-separated list of accepted parameters.

Required arguments:
  -N, --population-size=NUM     NUM is the parameter population size
  -E, --epsilons=EPS            EPS is comma-separated list of tolerances
                                that are passed to simulator
  -P, --parameter-names=NAMES   NAMES is comma-separated list of
                                parameter names
  -S, --simulator=CMD           CMD is simulator command
  -R, --prior-sampler=CMD       CMD is prior_sampler command
  -T, --perturber=CMD           CMD is perturber command
  -I, --prior-pdf=CMD           CMD is prior_pdf command
  -U, --perturbation-pdf=CMD    CMD is perturbation_pdf command
```
