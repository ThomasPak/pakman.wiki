This example shows how Pakman can be used to apply ABC methods to models
implemented using existing scientific libraries.  Moreover, the example also
demonstrates how to handle the special case where the simulator itself uses
MPI.

We first give a brief introduction to the cell-based model of epithelial cell
growth.  Then, we discuss how we implement a [standard
simulator](#standard-simulator) in Chaste that we can use with the `serial`
master.  Because Chaste uses MPI internally, we cannot directly use the `mpi`
master with the same simulator for reasons that we will explain in [MPI
simulator](#mpi-simulator).

# Epithelial cell growth

# Standard simulator

# MPI simulator
