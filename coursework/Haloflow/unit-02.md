# 02 · Nonblocking 3D stencil

[Course record](README.md) · [Haloflow @ 82c9cea0fa](https://github.com/SriAswin2005/Haloflow/tree/82c9cea0faa86cd28507f78d3a10b7f12eb44371) · 2026-12-13 · Level C

A rank owns nx × ny × nz cells per field in a px × py × pz decomposition. Rank arithmetic finds six face neighbors with MPI_PROC_NULL at the physical boundary. The halo width h=(d−1)/6 gives one layer for a seven-point stencil and two for thirteen points. IDX flattens padded storage with x contiguous.

Pack the six faces, post nonblocking receives and sends, and compute points independent of halo data. MPI_Waitall precedes unpacking. The remaining cells average the center and valid axial neighbors. The denominator decreases at physical boundaries. Positive-axis tests avoid counting an undirected edge twice. Strict sign changes exclude equality with the isovalue. MPI_Reduce sums counts by field before the buffers swap.

**Boundary caveat.** Lines 302–342 compare updated interior values with old halo values across rank boundaries. Internal edges use two updated values. A crossing count intended for one time level therefore needs a second exchange or an equivalent check. Compare one and multiple partitions using the same global field. Default initialization depends on rank, so matching seeds alone will not do.

Per step, computation scales with F·nx·ny·nz·h and exchanged face volume with F·h·(nx·ny + ny·nz + nx·nz). Two padded grids dominate memory. The report describes weak scaling. Inspect the timing spread by local size before generalizing.

From Assignment2/Assignment2 compile with `mpicc -O2 src.c -o src`. A recorded configuration is `mpirun -np 32 ./src 7 32 4 4 2 120 120 120 5 1000 2 500`. The second argument is parsed but unused. Match MPI ranks to the grid product. Below are medians of standalone decimal runtime lines in archived job outputs.


Archive | Runs | Min s | Median s | Max s
--- | --- | --- | --- | ---
assign2_32_120_19103 | 5 | 0.6986 | 0.6994 | 0.7196
assign2_32_240_19104 | 5 | 6.1333 | 6.1631 | 6.1691
assign2_48_120_19106 | 5 | 0.6934 | 0.6942 | 0.7050
assign2_48_240_19107 | 5 | 5.9725 | 6.0062 | 6.0216
assign2_64_120_19110 | 5 | 0.6873 | 0.6950 | 0.6991
assign2_64_240_19114 | 5 | 5.6755 | 5.7299 | 5.7584
assign2_96_120_19117 | 5 | 0.6940 | 0.6964 | 0.7106
assign2_96_240_19120 | 5 | 5.9516 | 5.9625 | 5.9857

## Evidence

- [Assignment2/Assignment2/Report.pdf](https://github.com/SriAswin2005/Haloflow/blob/82c9cea0faa86cd28507f78d3a10b7f12eb44371/Assignment2/Assignment2/Report.pdf)
- [Assignment2/Assignment2/plot.py](https://github.com/SriAswin2005/Haloflow/blob/82c9cea0faa86cd28507f78d3a10b7f12eb44371/Assignment2/Assignment2/plot.py)
- [Assignment2/Assignment2/src.c](https://github.com/SriAswin2005/Haloflow/blob/82c9cea0faa86cd28507f78d3a10b7f12eb44371/Assignment2/Assignment2/src.c)
