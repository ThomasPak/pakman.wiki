This example shows how Pakman can be used to apply ABC methods to models
implemented using existing scientific libraries.  Moreover, the example also
demonstrates how to handle the special case where the simulator itself uses
MPI.

We first give a brief introduction to the cell-based model of epithelial cell
growth.  Because the epithelial cell growth model is implemented in Chaste, we
explain how to build the example user executables in [Building the epithelial
cell growth example](#building-the-epithelial-cell-growth-example).  Then, we
discuss how we implement a [Standard simulator](#standard-simulator) that we
can use with the `serial` master.  Because Chaste uses MPI internally, we
cannot directly use the `mpi` master with the same simulator for reasons that
we will explain in [MPI simulator](#mpi-simulator).

In this tutorial, we use **Chaste version 2017.1**.  This Chaste release can be
found [here](https://github.com/Chaste/Chaste/releases/tag/2017.1).

# Epithelial cell growth model

When viewed from above, a sheet of epithelial cells resembles a polygon mesh.
In **vertex-based models** (VBMs), epithelial tissues are explicitly
represented by a two-dimensional polygon mesh, where each polygon corresponds
to a cell.  The edges correspond to cell-cell boundaries and the vertices are
intersections of cell-cell boundaries.

The motion of vertices is determined by an equation of motion that models the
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
have elapsed, the cell divides.  The following figure is an animation of an
example model simulation.

![Cell growth video](images/cell-growth.gif)

Since each cell divides at random times, the model is inherently stochastic.
In this tutorial, we treat the average cell cycle time `tcycle` as an unknown
parameter and the number of cells `Ncells` at the end of the simulation as the
simulated data.  The task is thus to infer the average cell cycle time `tcycle`
from an observed cell count `Ncells0`.  In this example, we let `Ncells0 = 13`.

# Building the epithelial cell growth example

In Chaste, a user project is developed in a directory under the `projects`
directory of the Chaste source tree.  When building Chaste, the user project is
recognised and built as part of Chaste.  See [this
link](https://chaste.cs.ox.ac.uk/trac/wiki/ChasteGuides/UserProjects) for more
information.

We have implemented the cell growth model as the Chaste project named
`chaste-project` under the `examples/epithelial-cell-growth` directory in the
Pakman source tree.  When running CMake on Pakman, CMake will automatically
create a symbolic link under the Chaste `projects` directory that points to
this Chaste project.  If a project with the name `chaste-project` already
exists, it is overwritten.  In addition, an external `cmake` command is run on
the Chaste build tree so that it is configured to build Pakman's
`chaste-project`.

Then, as part of the Pakman build, a custom CMake command visits the Chaste
build folder and runs the appropriate command to build `chaste-project`.  The
target executables are then copied to
`examples/epithelial-cell-growth/cell-standard-simulator`, where they are used
as user executables.  In other words, user executables are first built inside
the Chaste build tree, then copied into the Pakman build tree.

**The epithelial cell growth example can only be built if Pakman knows where
the Chaste source and build directories are.**  If the environment variables
`CHASTE_DIR` and `CHASTE_BUILD_DIR` are set, Pakman will use them as paths for
the Chaste source and build directories, respectively.  Alternatively, they can
be set as CMake variables by passing the flags
`-DCHASTE_DIR=/path/to/Chaste/source/tree` and
`-DCHASTE_BUILD_DIR=/path/to/Chaste/build/tree` to the CMake command when
configuring the Pakman build tree.  The CMake variables override the
environment variables if both are set.

If only `CHASTE_DIR` is set, Pakman will create its own Chaste build tree (this
is slower than using a pre-existing Chaste build tree because Chaste has to be
built from scratch).  If is `CHASTE_DIR` is not set, then the epithelial cell
growth example will be skipped entirely.

The optional CMake variable `CHASTE_BUILD_OPTIONS` allows the user to pass on
additional flags to the Chaste build command.  For example, when using Makefile
the user may specify `-DCHASTE_BUILD_OPTIONS="-j6"` so that 6 parallel jobs are
used when building Chaste.

For a full example, suppose that the Chaste source and build directory are
`$HOME/Chaste` and `$HOME/chaste-build`, respectively.  Moreover, we want to
pass the flag `-j6` to the Chaste build command.  Then the commands to build Pakman
with the epithelial cell example are as follows:

```
$ mkdir build
$ cd build
$ cmake .. -DCHASTE_DIR="$HOME/Chaste" \
    -DCHASTE_BUILD_DIR="$HOME/chaste-build" \
    -DCHASTE_BUILd_OPTIONS="-j6"
$ make
```

As part of configuring the Pakman build tree (with the `cmake` command),  a
symbolic link is made in `$HOME/Chaste/projects` that links to the Chaste
project `examples/epithelial-cell-growth/chaste-project`.  In addition, in this
stage CMake runs an external instance of CMake that configures the Chaste build
tree.  The external CMake instance is invoked as follows:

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
$ make -j6
```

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

The `simulator`

% Test standard simulator in shell

% Cannot suppress Chaste warnings --> wrap simulator shell

% Show command

% Mention shell scripts

% Show figure

# MPI simulator

% MPI application forking another MPI application is undefined.

% Fortunately, there is MPI_Comm_spawn = native dynamic process management

% Some limitations: - cannot terminate (have to wait until process has finished)
%                   - cannot discard stderr
%                   - cannot wrap in shell script

% PakmanMPIWorker.hpp for C++ programs, pakman_mpi_worker.h for C programs.

% Enable in Pakman command with --mpi-simulator flag

% Mention shell scripts
