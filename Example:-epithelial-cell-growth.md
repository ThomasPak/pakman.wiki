This example shows how Pakman can be used to apply ABC methods to models
implemented using existing scientific libraries.  Moreover, it also
demonstrates how to handle the special case where the simulator itself uses
MPI.  It is recommended that you go through the biased coin tutorials before
starting this tutorial (see [Example: biased coin flip and ABC
rejection](https://github.com/ThomasPak/pakman/wiki/Example:-biased-coin-flip-and-ABC-rejection)
and [Example: biased coin flip and ABC
SMC](https://github.com/ThomasPak/pakman/wiki/Example:-biased-coin-flip-and-ABC-SMC)).

We first give a brief introduction to the cell-based model of epithelial cell
growth in [Epithelial cell growth model](#epithelial-cell-growth-model).
Because the epithelial cell growth model is implemented in Chaste, we explain
how to build the example user executables in [Building the epithelial cell
growth example](#building-the-epithelial-cell-growth-example).  Then, we
discuss how we implement a [Standard simulator](#standard-simulator) that we
can use with the `serial` master.  Because Chaste uses MPI internally, we
cannot directly use the `mpi` master with the standard simulator for reasons
that we will explain in [MPI simulator](#mpi-simulator).

In this tutorial, we use **Chaste version 2017.1**.  This Chaste release can be
found [here](https://github.com/Chaste/Chaste/releases/tag/2017.1).

All the example code can be found in the directory
`build/examples/epithelial-cell-growth`, where `build` is the **build
directory**, and you are encouraged to try out the terminal commands as you go
through the example.  Throughout the tutorial, we assume that the current
directory is `build/examples/epithelial-cell-growth`.

> Quick instructions to build the epithelial cell example: Set the environment
> variables `CHASTE_DIR` and `CHASTE_BUILD_DIR` to the absolute paths of the
> Chaste source and build directories, respectively, before configuring and
> building Pakman.  Alternatively, set the CMake variables `CHASTE_DIR` and
> `CHASTE_BUILD_DIR`.

# Epithelial cell growth model

When viewed from above, a sheet of epithelial cells resembles a polygon mesh.
In **vertex-based models** (VBMs), epithelial tissues are explicitly
represented by a two-dimensional polygon mesh, where each polygon corresponds
to a cell.  The edges correspond to cell-cell boundaries and the vertices are
intersections of cell-cell boundaries.

The dynamics of vertices is determined by an equation of motion that models the
interfacial tension between cells, as well as each cell's resistance to
deformation.  Meanwhile, each cell is dividing, causing the tissue to grow.
Details on vertex-based models of epithelial tissue growth can be found in
[(Nagai and Honda
2001)](https://www.tandfonline.com/doi/abs/10.1080/13642810108205772).

In order to avoid artificially synchronous cell divisions, the cell cycle time
for each cell is sampled stochastically.  The average cell cycle time is
defined as `tcycle`, but the cell cycle proceeds in two phases.  First, a fixed
time duration lasting one third of `tcycle` elapses without cell division.
Then, the remainder of the cell cycle time is sampled from an exponential
distribution with a mean equal to two thirds of `tcycle`.  When both phases
have elapsed, the cell divides.  The following figure is an animation of a
model simulation.

![Cell growth video](images/cell-growth.gif)

Since each cell divides at random times, the model is stochastic.  In this
tutorial, we treat the average cell cycle time `tcycle` as an unknown parameter
and the number of cells `Ncells` at the end of the simulation as the simulated
data.  The task is thus to infer the average cell cycle time `tcycle` from an
observed cell count `Ncells0`.  In this example, we let `Ncells0 = 13`.

# Building the epithelial cell growth example

**Quick instructions: Set the environment variables `CHASTE_DIR` and
`CHASTE_BUILD_DIR` to the absolute paths of the Chaste source and build
directories, respectively, before configuring and building Pakman.
Alternatively, set the CMake variables `CHASTE_DIR` and `CHASTE_BUILD_DIR`.**

In Chaste, a user project is developed in a directory under the `projects`
directory of the Chaste source tree.  When building Chaste, the user project is
recognised and built as part of Chaste.  See [this
link](https://chaste.cs.ox.ac.uk/trac/wiki/ChasteGuides/UserProjects) for more
information.

We have implemented the cell growth model as a Chaste project named
`chaste-project` under the `examples/epithelial-cell-growth` directory in the
Pakman source tree.  When running CMake on Pakman, CMake will automatically
create a symbolic link under the Chaste `projects` directory that points to
this Chaste project.  If a project with the name `chaste-project` already
exists, it is overwritten.  In addition, an external `cmake` command is
executed on the Chaste build tree so that it is configured to build Pakman's
`chaste-project`.

Then, as part of the Pakman build, a custom CMake command visits the Chaste
build folder and runs the appropriate command to build `chaste-project`.  The
target executables are then copied to `examples/epithelial-cell-growth`, where
they are used as user executables.  In other words, user executables are first
built inside the Chaste build tree, then copied into the Pakman build tree.

**The epithelial cell growth example can only be built if Pakman knows where
the Chaste source and build directories are.**  If the environment variables
`CHASTE_DIR` and `CHASTE_BUILD_DIR` are set, Pakman will use them as paths for
the Chaste source and build directories, respectively.  These paths must be
absolute paths.  Alternatively, they can be set as CMake variables by passing
the flags `-DCHASTE_DIR=/path/to/Chaste/source/tree` and
`-DCHASTE_BUILD_DIR=/path/to/Chaste/build/tree` to the CMake command when
configuring the Pakman build tree.  The CMake variables override the
environment variables when both are set.

If only `CHASTE_DIR` is set, then Pakman will create its own Chaste build tree
(this is slower than using a pre-existing Chaste build tree because Chaste has
to be built from scratch).  If `CHASTE_DIR` is not set, then the epithelial
cell growth example will be skipped entirely.

The optional CMake variable `CHASTE_BUILD_OPTIONS` allows the user to pass on
additional flags to the Chaste build command.  For example, when using Makefile
the user may specify `-DCHASTE_BUILD_OPTIONS="-j6"` so that 6 parallel jobs are
used when building Chaste.

For a full example, suppose that the Chaste source and build directory are
`$HOME/Chaste` and `$HOME/chaste-build`, respectively.  Moreover, we want to
pass the flag `-j6` to the Chaste build command.  Then the commands to build
Pakman with the epithelial cell example are as follows (assuming the initial
working directory is the Pakman source directory):

```
$ mkdir build
$ cd build
$ cmake .. -DCHASTE_DIR="$HOME/Chaste" \
    -DCHASTE_BUILD_DIR="$HOME/chaste-build" \
    -DCHASTE_BUILD_OPTIONS="-j6"
$ make
```

As part of configuring the Pakman build tree (with the `cmake` command),  a
symbolic link is made in `$HOME/Chaste/projects` that links to the Chaste
project `examples/epithelial-cell-growth/chaste-project`.  In addition, in this
stage CMake runs an external instance of CMake that configures the Chaste
build tree.  The external CMake instance performs the equivalent of the
following commands:

```
$ cd $HOME/chaste-build
$ cmake $HOME/Chaste
```

When Pakman is subsequently built (with the `make` command), it runs the
appropriate build command on the Chaste build directory, with the optional
Chaste build options `CHASTE_BUILD_OPTIONS`.  In our example, part of the
Pakman build process involves executing the following external commands:

```
$ cd $HOME/chaste-build
$ make -j6 <target>...
```

Here, `<target>...` represents the simulator executables.

# Standard simulator

We let the prior distribution on `tcycle` be the uniform distribution on the
interval `[5, 25]`.  Moreover, for the ABC SMC method, we use a normal
distribution centred on the source parameter with a standard deviation of `1`
as the perturbation kernel.  Hence, the user executables **prior_sampler**,
**prior_pdf**, **perturber**, and **perturbation_pdf** used here are analogous
to the ones used for the biased coin example.  A more detailed treatment of
these user executables can be found in [Example: biased coin flip and ABC
rejection](https://github.com/ThomasPak/pakman/wiki/Example:-biased-coin-flip-and-ABC-rejection)
and [Example: biased coin flip and ABC
SMC](https://github.com/ThomasPak/pakman/wiki/Example:-biased-coin-flip-and-ABC-SMC).

The **simulator** user executable reads an `epsilon` and a candidate parameter
`tcycle*` from standard input and performs the following tasks:

* Simulate the growth of epithelial cells with the given average cell cycle
  time `tcycle*` for a fixed time duration to obtain the simulated number of
  cells `Ncells*` at the end of the simulation.
* Read a data file containing the observed number of cells `Ncells0`.
* Calculate the absolute difference between simulated and observed data and
  accept if it is lower than the given tolerance `epsilon`.

We specify the data file containing the observed data as a command-line
argument to the simulator.  Running the executable `cell-standard-simulator`
without arguments prints out a usage statement:

```
$ cd build/examples/epithelial-cell-growth
$ ./cell-standard-simulator
Usage: ./cell-standard-simulator DATAFILE [--keep-testoutput]
```

> The optional argument `--keep-testoutput` tells the executable to not remove
> the data generated by Chaste after finishing the simulation.  If this
> argument not given, the Chaste data will be automatically removed.

We assume that the observed cell count is `13`, so we save this in the text
file `cell_count.txt` and run the simulator with `epsilon = 0` and `tcycle* =
15`.

```
$ echo 13 > cell_count.txt 
$ ./cell-standard-simulator cell_count.txt 
Enter epsilon   # stderr
0               # stdin
Enter tcycle    # stderr
15              # stdin
Temporary directory: /home/thomas/pakman-build/examples/epithelial-cell-growth/testoutput/tmp.2IjXGf # stderr
Observed cell count: 13     # stderr
Simulated cell count: 12    # stderr
reject                      # stdout
Chaste warning: in file /home/thomas/Chaste/cell_based/src/simulation/numerical_methods/AbstractNumericalMethod.cpp at line 183: Vertices are moving more than half the CellRearrangementThreshold. This could cause elements to become inverted so the motion has been restricted. Use a smaller timestep to avoid these warnings. # stdout
```

> Comments were added to show to which device (stdin, stdout or stderr) each
> line was written to.

In this case, we simulate a cell count of 12, so the simulator rejects the
candidate parameter by writing `reject` to the standard output (stdout).
However, Chaste also prints a warning to stdout.  When Pakman tries to parse
the stdout of the simulator directly, it will result in an error because Pakman
cannot interpret the output.

As a result, we need to wrap the executable in a shell script that redirects
Chaste warnings to stderr before passing on the stdout to Pakman.  We do this
in the shell script `run-cell-standard-simulator.sh`:

```Bash
#!/bin/bash
set -euo pipefail

tmpfile=$(mktemp)

./cell-standard-simulator "$@" > $tmpfile

EXIT_CODE=$?

cat $tmpfile | grep 'Chaste warning' 1>&2
cat $tmpfile | grep -v 'Chaste warning'

rm -f $tmpfile

exit $EXIT_CODE
```

> The special Bash variable `$@` expands to the command-line arguments given to
> the script.  Thus, if the script is called as
> `./run-cell-standard-simulator.sh cell_count.txt`, `$@` is replaced by
> `cell_count.txt`.

This script creates a temporary file to store the stdout of
`cell-standard-simulator` and also saves its exit code.  It then writes any
Chaste warnings to stderr and the rest to stdout.  The temporary file is
removed and the script exits with the same exit code that
`cell-standard-simulator` exited with.

When using external libraries or software packages, it will often be necessary
to wrap the main executable in a shell script to perform this kind of
postprocessing, since you are not always in full control of the output
generated by the executable.

## ABC rejection method

We have named the prior_sampler user executable `cell-prior-sampler` to
distinguish it from the user executable in biased coin example (although the
implementation is virtually the same).  Because our chosen prior distribution
is a uniform distribution on the interval `[5, 25]`, we invoke it as
`./cell-prior-sampler 5 25`.  The command to run Pakman with the `serial`
master and `rejection` controller is then:

```
$ ../../src/pakman serial rejection \
    --discard-child-stderr \
    --ignore-errors \
    --number-accept=10 \
    --epsilon=0 \
    --parameter-names=tcycle \
    --simulator="./run-cell-standard-simulator.sh cell_count.txt" \
    --prior-sampler="./cell-prior-sampler 5 25"
tcycle
10.528644720823905
17.753804780282056
15.010723857434465
18.556929484722581
14.166497918123902
17.789812216074665
11.60894427775612
11.608614785526703
17.331290956305665
17.172600656929959
```

> Since we are in the directory `build/examples/epithelial-cell-growth`, the
> relative path to the Pakman executable is `../../src/pakman`.

We have added the option `--ignore-errors` because in some rare instances
Chaste simulations can fail because of numerical issues and return with nonzero
exit code.  By default, Pakman terminates when a simulation fails (i.e. when a
simulator returns with a nonzero exit code).  We have added the option to
ignore failed simulations when this behaviour is not desirable.

The executables for this example can be found in the directory
`build/examples/epithelial-cell-growth`.  The script
`run-abc-rejection-serial-example.sh` runs this example, and saves the accepted
parameters in a text file. The accepted parameters are then plotted in a
histogram using the Python script `plot-histogram.py`.  By default, this script
will only generate 10 accepted parameters.  When you call it with an optional
argument `N`, it will run ABC rejection until `N` accepted parameters have been
obtained.

## ABC SMC method

The user executables for the prior_pdf, perturber, and perturbation_pdf are
`cell-prior-pdf`, `cell-perturber`, and `cell-perturbation-pdf`, respectively.
We chose a normal distribution as the perturbation kernel with a standard
deviation of `1`, so we call the perturber and perturbation_pdf as
`cell-perturber 1` and `cell-perturbation-pdf 1`, respectively.  The command to
run Pakman with the `serial` master and `smc` controller is as follows:

```
$ ../../src/pakman serial smc \
    --discard-child-stderr \
    --ignore-errors \
    --population-size=10 \
    --epsilons=4,3,2,1,0 \
    --parameter-names=tcycle \
    --simulator="./run-cell-standard-simulator.sh cell_count.txt" \
    --prior-sampler="./cell-prior-sampler 5 25" \
    --prior-pdf="./cell-prior-pdf 5 25" \
    --perturber="./cell-perturber 1" \
    --perturbation-pdf="./cell-perturbation-pdf 1"
tcycle
14.819027267406883
19.746795827658811
14.703754551635438
15.912632946285699
14.320765123269357
15.658686851340383
15.254314313832724
16.561067116192635
15.967688206065421
14.05710856417512
```

> Since we are in the directory `build/examples/epithelial-cell-growth`, the
> relative path to the Pakman executable is `../../src/pakman`.

The script `run-abc-smc-serial-example.sh` runs this example, and plots the
results using `plot-histogram.py`, similarly to the script for running the ABC
rejection method.  By default, this script will use a population size of 10.
When you call it with an optional integer argument `N`, it will run ABC SMC
with a population size of `N`.  We ran the ABC SMC algorithm for `N = 1999` and
obtained the following histogram.

![Epithelial cell growth ABC SMC histogram](images/cell-smc-histogram.png)

# MPI simulator

Ideally, we would take our standard simulator and run it with the `mpi` master,
instantly parallelising the simulator over all available resources.  This is
indeed the case for most simulators.  However, when you try this with the
simulator `cell-standard-simulator`, you will most likely get an error message
of the following type:
 
```
$ mpiexec -n 1 ../../src/pakman mpi rejection \
    --discard-child-stderr \
    --ignore-errors \
    --number-accept=10 \
    --epsilon=0 \
    --parameter-names=tcycle \
    --simulator="./run-cell-standard-simulator.sh cell_count.txt" \
    --prior-sampler="./cell-prior-sampler 5 25"
[localhost:30740] *** Process received signal ***
[localhost:30740] Signal: Segmentation fault (11)
[localhost:30740] Signal code: Address not mapped (1)
[localhost:30740] Failing at address: 0x28
[localhost:30740] [ 0] /lib/x86_64-linux-gnu/libpthread.so.0(+0x12890)[0x7fe85d636890]
[localhost:30740] [ 1] /usr/lib/x86_64-linux-gnu/openmpi/lib/openmpi/mca_pmix_pmix112.so(+0x31433)[0x7fe85124b433]
[localhost:30740] [ 2] /usr/lib/x86_64-linux-gnu/libopen-pal.so.20(opal_libevent2022_event_base_loop+0x7f1)[0x7fe85d8a8c31]
[localhost:30740] [ 3] /usr/lib/x86_64-linux-gnu/openmpi/lib/openmpi/mca_pmix_pmix112.so(+0x2efcd)[0x7fe851248fcd]
[localhost:30740] [ 4] /lib/x86_64-linux-gnu/libpthread.so.0(+0x76db)[0x7fe85d62b6db]
[localhost:30740] [ 5] /lib/x86_64-linux-gnu/libc.so.6(clone+0x3f)[0x7fe85d35488f]
[localhost:30740] *** End of error message ***
Segmentation fault (core dumped)
```

The reason for this is that Chaste uses the
[PETSc](https://www.mcs.anl.gov/petsc/) library, which in turn uses MPI.  Even
though the vertex-based model in Chaste is not parallelised, the use of the
PETSc library means that MPI is always initialised when running a simulation in
Chaste.  This causes an error because an MPI application forking another MPI
application is not defined by the [MPI
standard](https://www.mpi-forum.org/docs/) and is not supported by current
MPI libraries (and likely never will be).

Fortunately, there exists a mechanism native to the MPI standard for the
creation of new processes.  In particular, the MPI function `MPI_Comm_spawn`
allows you to spawn a new MPI process and provides an MPI communicator to
communicate with the child MPI process after it has been created.

However, in order to maintain portability, spawned MPI processes have certain
limitations when it comes to process control.  Firstly, there is no way to
force the termination of a process spawned using `MPI_Comm_spawn`.  When using
a "standard" simulator, Pakman can send system signals to terminate Workers
before they have finished their simulations, for example when an ABC SMC
generation has finished, or the requisite number of parameters have been
accepted in ABC rejection.  This is not possible for spawned MPI processes
however, so Pakman has no choice but to wait for the simulation to finish.

Secondly, it is impossible to discard the standard error of process created
using `MPI_Comm_spawn`, so the flag `--discard-child-stderr` does not have any
effect.  Thirdly, spawned MPI programs cannot be wrapped in a shell script
because this is not defined by the MPI standard.

Most importantly, using an MPI-based simulator with Pakman breaks Pakman's
modular framework because now the communication between Pakman and the
simulator has to happen through MPI.  Therefore, the protocol for communicating
between Pakman and the simulator has to be compiled into the user executable.
So far, we have implemented the communication protocol as a C header and as a
C++ header in `include/pakman_mpi_worker.h` and `include/PakmanMPIWorker.hpp`,
respectively.

These headers define a **Pakman MPI Worker**.  The two roles of a Pakman MPI
Worker are to communicate with Pakman and to run user-defined simulations.

## C: pakman_mpi_worker.h

When writing an MPI simulator in C, the user needs to define a function with
the following signature:

```C
int simulator(int argc, char *argv[],
            const char *input_string, char **p_output_string);
```

This function should perform the same tasks that a standard simulator user
executable would do; given some command-line argument and an input_string
(which contains a tolerance and a parameter), run a simulation, compare the
simulated data to the observed data and return an output string (containing
either `accept` or `reject`).  Moreover, the return value is considered the
"exit code" of the simulation; a nonzero return value indicates that an error
has occurred during the simulation.

After defining this function, it should be passed on as a function pointer to
the function `pakman_run_mpi_worker`, defined in `include/pakman_mpi_worker.h`
with the signature

```C
int pakman_run_mpi_worker(
        int argc, char *argv[],
        int (*simulator)(int argc, char *argv[],
            const char *input_string, char **p_output_string));
```

Hence the `main` body of an MPI simulator written in C should look like this:


```C
#include "pakman_mpi_worker.h"

/* ...
 * Definition of simulator
 * ...
 */

int main(int argc, char *argv[])
{
    /* Initialize MPI */
    MPI_Init(NULL, NULL);

    /* Run MPI Worker */
    pakman_run_mpi_worker(argc, argv, &simulator);

    /* Finalize MPI */
    MPI_Finalize();

    return 0;
}
```

Note that the user still needs to call `MPI_Init` and `MPI_Finalize`, otherwise
the MPI Worker will attempt to call MPI functions without initializing MPI.

When Pakman is invoked with an MPI simulator, it will spawn the MPI Worker once
and repeatedly execute the `simulator` function to run simulations.  Only when
Pakman terminates will the MPI Worker receive a termination signal (through
MPI) from Pakman.  This is contrast to the standard Worker, which is forked
from Pakman for every new simulation.

## C++: PakmanMPIWorker.hpp

When writing an MPI simulator in C++, the user can perfectly use
`pakman_mpi_worker.h` as before.  However, it is also possible to use
`PakmanMPIWorker.hpp`, which has the advantage that it is not constrained to
function pointers, but rather accepts instantiations of the
[`std::function`](http://www.cplusplus.com/reference/functional/function/)
class.  This class can wrap any callable element, including function pointers.
In our case, the expected `std::function` object is of the following type:

```C++
std::function<int(int argc, char** argv, const std::string& input_string,
    std::string& output_string)>
```

The arguments and return value retain the same meaning as in
`pakman_mpi_worker.h`.

This function object should then be passed to the constructor of the class
`PakmanMPIWorker`, defined in `include/PakmanMPIWorker.hpp`.  Finally, to run
the MPI simulator, the user needs to call `PakmanMPIWorker::run()` on the
created object.

Assuming that the simulator function is defined as a normal function, the
`main` body of an MPI simulator written with `PakmanMPIWorker.hpp` should look
like:

```C++
#include "PakmanMPIWorker.hpp"

// ...
// Definition of simulator
// ...

int main(int argc, char *argv[])
{
    // Initialize MPI
    MPI_Init(nullptr, nullptr);

    // Create MPI Worker
    PakmanMPIWorker worker(&simulator);

    // Run MPI Worker
    worker.run(argc, argv);

    // Finalize MPI
    MPI_Finalize();

    return 0;
}
```

As before, the user still needs to call `MPI_Init` and `MPI_Finalize`.

## Running Pakman with an MPI simulator

We used `PakmanMPIWorker.hpp` to implement an MPI simulator for the epithelial
cell growth model.  Since MPI simulators are designed to communicate with
Pakman through MPI however, not through standard input and output, it is not
possible to directly test MPI simulators in the shell.

To make testing easier, we have implemented a utility executable that spawns an
MPI simulator and communicates with the MPI Worker in the same way that Pakman
does.  This executable can be found in
`/path/to/build/utils/run-mpi-simulator`:

```
$ ../../utils/run-mpi-simulator
Usage: run-mpi-simulator <mpi simulator> <mpi simulator args>...
Read epsilon and parameter from stdin, launch mpi simulator,
and pass epsilon and parameter as input to mpi simulator.
Once the mpi simulator has finished, print output to stdout.
```

> Since we are in the directory `build/examples/epithelial-cell-growth`, the
> relative path to the run-mpi-simulator executable is
> `../../utils/run-mpi-simulator`.

We test the MPI simulator `cell-mpi-simulator`:

```
$ mpiexec -n 1 ../../utils/run-mpi-simulator ./cell-mpi-simulator cell_count.txt
0               # stdin
15              # stdin
Epsilon: 0      # stderr
Tcycle: 15      # stderr
Temporary directory: /home/thomas/pakman-build/examples/epithelial-cell-growth/testoutput/tmp.fWXm27    # stderr
Observed cell count: 13     # stderr
Simulated cell count: 17    # stderr
reject                      # stdout
Chaste warning: in file /home/thomas/Chaste/cell_based/src/simulation/numerical_methods/AbstractNumericalMethod.cpp at line 183: Vertices are moving more than half the CellRearrangementThreshold. This could cause elements to become inverted so the motion has been restricted. Use a smaller timestep to avoid these warnings. # stdout 
```

> Comments were added to show to which device (stdin, stdout or stderr) each
> line was written to.

As mentioned earlier, we cannot suppress the messages written to standard error
by an MPI simulator.  Therefore, we have added an optional `--silent` flag to
that prevents the simulator from writing to stderr.

```
$ mpiexec -n 1 ../../utils/run-mpi-simulator ./cell-mpi-simulator cell_count.txt --silent
0               # stdin
15              # stdin
reject          # stdout
Chaste warning: in file /home/thomas/Chaste/cell_based/src/simulation/numerical_methods/AbstractNumericalMethod.cpp at line 183: Vertices are moving more than half the CellRearrangementThreshold. This could cause elements to become inverted so the motion has been restricted. Use a smaller timestep to avoid these warnings. # stdout 
```

This does not get rid of the Chaste warnings written to stdout, as that is
beyond our control.  However, this is not a critical issue because Pakman only
receives what the `simulator` returns as the output string.  The utility
executable `run-mpi-simulator` merely relays this output string to stdout, but
Pakman does not ever see the stdout of an MPI simulator.  It does mean however,
that the terminal will be flooded with Chaste warnings while running Pakman.

When we use an MPI simulator with Pakman, we need to use the flag
`--mpi-simulator` so that it knows that it should use `MPI_Comm_spawn` instead
of `fork` to spawn the Worker and use MPI functions to communicate with the
Worker.  Since the output of Pakman will be littered with Chaste warnings, we
save the output in a text file first, then remove all the Chaste warnings
before printing out the accepted parameters.  The prior_sampler user executable
remains the same, so the command to use Pakman with `cell-mpi-simulator` with
the `mpi` master and `rejection` controller is:

```
$ mpiexec -n 4 --oversubscribe \
    ../../src/pakman mpi rejection \
    --mpi-simulator \
    --ignore-errors \
    --number-accept=10 \
    --epsilon=0 \
    --parameter-names=tcycle \
    --simulator="./cell-mpi-simulator cell_count.txt --silent" \
    --prior-sampler="./cell-prior-sampler 5 25" \
    > abc-rejection-mpi.out
$ grep -v 'Chaste warning' abc-rejection-mpi.out > tmp
$ mv tmp abc-rejection-mpi.out
$ cat abc-rejection-mpi.out
tcycle
19.030916392440496
17.438061882745725
18.552048387014683
17.346931497245123
21.995500653747094
19.43106624951503
13.643313830601283
17.776579726701979
15.548986437692758
13.826088620825566
```

> The `--oversubscribe` flag may be necessary when running Pakman with OpenMPI
> to tell `mpiexec` that launching more MPI processes than there are processor
> cores is allowable.

The script `run-abc-rejection-mpi-example.sh` will run this example and plot
the results with the Python script `plot-histogram.py`, similarly to
`run-abc-rejection-serial-example.sh`.

When applying the ABC SMC method, the user executables perturber, prior_pdf,
and perturbation_pdf remain the same.  The command to use Pakman with the `mpi`
master and `smc` controller is thus:

```
$ mpiexec -n 4 --oversubscribe \
    ../../src/pakman mpi smc \
    --mpi-simulator \
    --ignore-errors \
    --population-size=10 \
    --epsilons=4,3,2,1,0 \
    --parameter-names=tcycle \
    --simulator="./cell-mpi-simulator cell_count.txt --silent" \
    --prior-sampler="./cell-prior-sampler 5 25" \
    --prior-pdf="./cell-prior-pdf 5 25" \
    --perturber="./cell-perturber 1" \
    --perturbation-pdf="./cell-perturbation-pdf 1" \
    > abc-smc-mpi.out
$ grep -v 'Chaste warning' abc-smc-mpi.out > tmp
$ mv tmp abc-smc-mpi.out
$ cat abc-smc-mpi.out
tcycle
12.376152929656314
16.597185601554568
13.721474657429926
14.953520480866311
13.201683118920235
14.936916275205405
17.948343581678678
14.864284159504459
16.754568250556119
20.710178255372391
```

The script `run-abc-smc-mpi-example.sh` will run this example and plot the
results with the Python script `plot-histogram.py`, similarly to
`run-abc-smc-serial-example.sh`.
