# Haloflow

CS633 pairs blocking rank exchanges with a 3D halo stencil and crossing counter.

**C · Understands the implementation** · Independent implementation reported within CS633 group context. Individual task split unknown.

[Public repository](https://github.com/SriAswin2005/Haloflow) · Coursework · Implementation present · Static review · 2026-12-13

[main @ 82c9cea0fa](https://github.com/SriAswin2005/Haloflow/tree/82c9cea0faa86cd28507f78d3a10b7f12eb44371) · 1 commits · 2026-08-25 to 2026-08-25

Both reports identify a CS633 group. The owner reports independent implementation and code-level understanding. Exact division of responsibilities for the group submissions is unknown. The numbered records distinguish the two computations and include measurements derived from existing files.

## Reading the performance evidence

The timing files are historical outputs. Their medians can be recalculated without rerunning MPI. Rank counts, local problem sizes and communication schedules differ between assignments. A small elapsed time cannot be interpreted as speedup without a comparable baseline. The local Open MPI wrapper was present but compilation failed because mpi.h was absent. Neither MPI binary was run.

- [01 · Blocking rank exchanges](unit-01.md)
- [02 · Nonblocking 3D stencil](unit-02.md)

## Source guide

- [Assignment1/Assignment1/Report.pdf](https://github.com/SriAswin2005/Haloflow/blob/82c9cea0faa86cd28507f78d3a10b7f12eb44371/Assignment1/Assignment1/Report.pdf)
- [Assignment1/Assignment1/Timing_Boxplot.pdf](https://github.com/SriAswin2005/Haloflow/blob/82c9cea0faa86cd28507f78d3a10b7f12eb44371/Assignment1/Assignment1/Timing_Boxplot.pdf)
- [Assignment1/Assignment1/plot.py](https://github.com/SriAswin2005/Haloflow/blob/82c9cea0faa86cd28507f78d3a10b7f12eb44371/Assignment1/Assignment1/plot.py)
- [Assignment1/Assignment1/src.c](https://github.com/SriAswin2005/Haloflow/blob/82c9cea0faa86cd28507f78d3a10b7f12eb44371/Assignment1/Assignment1/src.c)
- [Assignment2/Assignment2/Report.pdf](https://github.com/SriAswin2005/Haloflow/blob/82c9cea0faa86cd28507f78d3a10b7f12eb44371/Assignment2/Assignment2/Report.pdf)
- [Assignment2/Assignment2/plot.py](https://github.com/SriAswin2005/Haloflow/blob/82c9cea0faa86cd28507f78d3a10b7f12eb44371/Assignment2/Assignment2/plot.py)
- [Assignment2/Assignment2/requirements.txt](https://github.com/SriAswin2005/Haloflow/blob/82c9cea0faa86cd28507f78d3a10b7f12eb44371/Assignment2/Assignment2/requirements.txt)
- [Assignment2/Assignment2/src.c](https://github.com/SriAswin2005/Haloflow/blob/82c9cea0faa86cd28507f78d3a10b7f12eb44371/Assignment2/Assignment2/src.c)
- [README.md](https://github.com/SriAswin2005/Haloflow/blob/82c9cea0faa86cd28507f78d3a10b7f12eb44371/README.md)

44 of 61 tracked files processed as text. See [coverage](../../maintenance/COVERAGE_REPORT.md) for exclusions.

[Repository index](../../REPOSITORY_INDEX.md) · [Attribution rules](../../AI_CONTEXT.md)
