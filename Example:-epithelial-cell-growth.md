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

# Epithelial cell growth model

When viewed from above, a sheet of epithelial cells resembles a polygon mesh.
In the vertex-based cell model, epithelial tissues are explicitly represented
by a two-dimensional polygon mesh, where each polygon corresponds to a cell.
The edges correspond to cell-cell boundaries and the vertices are intersections
of cell-cell boundaries.

The motion of vertices is determined by an equation of motion that models the
interfacial tension between cells, as well as each cell's resistance to
deformation.  Meanwhile, each cell is dividing, causing the tissue to grow.

# Standard simulator

# MPI simulator
