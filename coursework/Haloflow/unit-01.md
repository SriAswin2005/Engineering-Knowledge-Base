# 01 · Blocking rank exchanges

[Course record](README.md) · [Haloflow @ 82c9cea0fa](https://github.com/SriAswin2005/Haloflow/tree/82c9cea0faa86cd28507f78d3a10b7f12eb44371) · 2026-12-13 · Level C

Each eligible rank sends M doubles to a partner at offset D1 for squaring and D2 for a logarithm. For each offset the parity of the rank block alternates send-first and receive-first roles. Distinct tags separate the exchanges. The next iteration uses the squared result modulo 100000 and scales the logarithmic result by 100000. Inspect the log domain if changing initialization.

Each rank processes O(TM) elements for T steps with O(M) working buffers. Rank zero receives scalar maxima from eligible senders. Rank zero also issues a blocking send to itself before the receive loop. This relies on implementation buffering and is a portability concern. The nested D2 conditions assume compatible distances.

From Assignment1/Assignment1 compile with `mpicc -O2 src.c -lm -o assignment_try`. The P8 script corresponds to `mpirun -np 8 ./assignment_try 262144 2 4 10 1000`. Output columns are the two maxima and elapsed seconds. The following medians use the third field of the archived timing files.


Archive | Runs | Min s | Median s | Max s
--- | --- | --- | --- | ---
Timing_P16_M1048576 | 5 | 0.8089 | 0.9540 | 0.9654
Timing_P16_M262144 | 5 | 0.3872 | 0.4972 | 0.5005
Timing_P32_M262144 | 5 | 0.7092 | 0.8095 | 0.8672
Timing_P8_M1048576 | 5 | 0.4069 | 0.4080 | 0.4091
Timing_P8_M262144 | 5 | 0.1034 | 0.1040 | 0.1042

## Evidence

- [Assignment1/Assignment1/Report.pdf](https://github.com/SriAswin2005/Haloflow/blob/82c9cea0faa86cd28507f78d3a10b7f12eb44371/Assignment1/Assignment1/Report.pdf)
- [Assignment1/Assignment1/Timing_Boxplot.pdf](https://github.com/SriAswin2005/Haloflow/blob/82c9cea0faa86cd28507f78d3a10b7f12eb44371/Assignment1/Assignment1/Timing_Boxplot.pdf)
- [Assignment1/Assignment1/plot.py](https://github.com/SriAswin2005/Haloflow/blob/82c9cea0faa86cd28507f78d3a10b7f12eb44371/Assignment1/Assignment1/plot.py)
- [Assignment1/Assignment1/src.c](https://github.com/SriAswin2005/Haloflow/blob/82c9cea0faa86cd28507f78d3a10b7f12eb44371/Assignment1/Assignment1/src.c)
