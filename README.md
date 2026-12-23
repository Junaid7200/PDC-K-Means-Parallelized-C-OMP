# K-Means Clustering Parallelized with OpenMP (C)

Assignment 1 for the Parallel and Distributed Computing course (CSC-3075) at National Textile University, Faisalabad, submitted in March 2025. The task was to take a loop-heavy program, parallelize it with OpenMP and analyze the gains. I chose K-Means clustering: a sequential C baseline on 1 million 2D points, then OpenMP versions with different thread counts, scheduling policies and chunk sizes, with timing, speedup, efficiency and Amdahl's Law analysis in the report.

## How the parallel version works

K-Means repeats two steps until no point changes cluster (or 100 iterations pass): assign each point to its nearest centroid, then move each centroid to the mean of its points.

- **Assignment step:** `#pragma omp parallel for` over the points, with a `reduction(|:changed)` so every thread can flag a change safely.
- **Update step:** each thread sums its share of points into thread-local sums and counts (`#pragma omp for nowait`), then merges them into the shared totals inside a `#pragma omp critical` block, which avoids a race on every point.
- **Timing:** `omp_get_wtime()` around the clustering loop.

## Key results (from the report)

- Best configuration: **dynamic scheduling with 2k chunks, 5.51x speedup** over the sequential version.
- About 90.6% of the work is parallelizable, giving a theoretical maximum speedup of about 10.64x by Amdahl's Law.
- Going from 8 to 12 threads improved speedup by only 16% while efficiency fell from 63.4% to 49.0%.
- With the best chunk sizes, dynamic scheduling beat static scheduling by about 4.4%. Very large static chunks (500k) were much slower because threads sat idle.

## What is inside

| File | What it is |
| --- | --- |
| `Understanding_KMeans.c` | A small 10-point version that prints each point's cluster, used to understand the algorithm. |
| `K_means_seq.c` | Sequential baseline on 1,000,000 points, K = 3. |
| `K_means_para.c` | OpenMP version with default scheduling. |
| `Parameterized.c` | Same OpenMP version, taking the thread count as a command line argument for the thread scaling tests. |
| `K_means_static.c` | OpenMP with `schedule(static, chunk)` for the static chunk size tests. |
| `K_means_dynamic.c` | OpenMP with `schedule(dynamic, chunk)` for the dynamic chunk size tests. |
| `1167-PDC-A1-Report.pdf` | Full report: code walkthrough, timings, charts and speedup analysis. |
| `PDC-A1-Analysis.xlsx` | Raw timing data and speedup and efficiency calculations. |

## Tech

C, OpenMP, GCC.

## How to run

```bash
gcc -fopenmp -O2 K_means_seq.c -o kmeans_seq && ./kmeans_seq
gcc -fopenmp -O2 K_means_para.c -o kmeans_para && ./kmeans_para
gcc -fopenmp -O2 Parameterized.c -o kmeans_threads && ./kmeans_threads 8   # number of threads
```

Change the chunk size in the `schedule(...)` clause of `K_means_static.c` or `K_means_dynamic.c` to repeat the chunk size tests.
