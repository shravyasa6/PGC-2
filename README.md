# PGC-2 | Comparative Study of Pthreads and OpenMP

## Introduction

Parallel programming allows a computational task to be divided among multiple threads so that different parts can execute concurrently.

This experiment investigates two shared-memory parallel programming techniques: POSIX Threads (Pthreads) and OpenMP.

Both techniques are implemented using C to perform a large numerical summation workload. Their execution times, speedup and parallel efficiency are measured and compared against a sequential implementation.

The experiment also explores thread coordination, workload partitioning, synchronization and problems that can occur when multiple threads access shared data.

## 1. Aim of the Experiment

The purpose of this experiment is to study and implement multithreading concepts using Pthreads and OpenMP.

The specific goals are:

- Create and manage individual and multiple threads.
- Understand how computational tasks are divided among threads.
- Implement parallel summation using Pthreads and OpenMP.
- Demonstrate race conditions in shared variables.
- Apply mutex locks and critical sections for synchronization.
- Understand the role of barriers in coordinating threads.
- Evaluate execution time for different thread configurations.
- Compare the performance of both parallel programming models.

## 2. Software and Development Environment

| Component | Details |
|---|---|
| Programming language | C |
| Operating environment | Ubuntu on WSL2 |
| Compiler | GCC |
| Threading library | POSIX Threads |
| Parallel framework | OpenMP |
| Graph generation | Python |
| Version control | Git and GitHub |
| Reported logical processors | 32 |

## 3. Concepts Implemented

### A. Sequential Execution

A sequential program executes instructions one after another using a single execution thread.

It is used as the reference implementation against which parallel execution is evaluated.

Recorded baseline time: **1.418018 seconds**.

### B. POSIX Threads (Pthreads)

Pthreads is a C library that allows programmers to create, control and synchronize threads manually.

The experiment implements the following operations:

- Starting and terminating a thread.
- Creating multiple worker threads.
- Passing information to worker functions.
- Dividing an array or numerical workload into smaller sections.
- Combining partial results.
- Demonstrating incorrect shared-variable updates.
- Correcting synchronization problems using mutex locks.

Important Pthreads functions:

| Function | Purpose |
|---|---|
| `pthread_create()` | Starts a new thread |
| `pthread_join()` | Waits for a thread to finish |
| `pthread_mutex_lock()` | Acquires a mutex |
| `pthread_mutex_unlock()` | Releases a mutex |

### C. OpenMP Programming

OpenMP provides a higher-level approach to parallel programming using compiler directives.

It enables multiple threads to execute portions of a program without requiring manual thread creation for every parallel region.

The experiment covers:

- Parallel region creation.
- Thread identification.
- Loop-level workload distribution.
- Reduction-based summation.
- Race condition analysis.
- Critical section implementation.
- Synchronization using barriers.

Important OpenMP constructs:

| Construct | Purpose |
|---|---|
| `#pragma omp parallel` | Creates a parallel region |
| `#pragma omp parallel for` | Distributes loop iterations |
| `reduction(+:sum)` | Combines partial results |
| `#pragma omp critical` | Protects shared operations |
| `#pragma omp barrier` | Synchronizes threads |
| `omp_get_thread_num()` | Returns the current thread ID |

## 4. Numerical Workload

A large summation problem is used to compare the performance of the implementations.

**Workload size:** 1,000,000,000 iterations.

The calculation performed is:

\[
S=\sum_{i=0}^{10^9-1}i\times10^{-6}
\]

Expected numerical result:

\[
S=499999999500.00
\]

Different thread configurations are tested to understand how workload distribution affects execution time.

| Implementation | Thread configurations |
|---|---|
| Sequential | 1 |
| Pthreads | 1, 2, 4, 6, 16 |
| OpenMP | 1, 2, 4, 6, 16 |

## 5. Program Inventory

### Pthreads Source Programs

| File | Implemented concept |
|---|---|
| `thread1.c` | Basic thread creation |
| `thread2.c` | Multiple worker threads |
| `thread_sum.c` | Work partitioning and summation |
| `race.c` | Shared-variable race condition |
| `mutex.c` | Mutual exclusion |
| `pthread_perf.c` | Performance measurement |

### OpenMP Source Programs

| File | Implemented concept |
|---|---|
| `omp1.c` | Parallel execution and thread IDs |
| `omp_sum.c` | Parallel summation |
| `omp_race.c` | Race condition |
| `omp_critical.c` | Critical section |
| `omp_barrier.c` | Thread synchronization |
| `omp_perf.c` | Performance measurement |

### Sequential Source Program

`sequential.c` provides the baseline implementation for performance evaluation.

## 6. Benchmark Measurements

The following execution times were recorded for both parallel approaches.

### Execution Time (seconds)

| Number of threads | Pthreads | OpenMP |
|---:|---:|---:|
| 1 | 1.405171 | 1.393317 |
| 2 | 0.718377 | 0.717785 |
| 4 | 0.358913 | 0.359875 |
| 6 | 0.240157 | 0.240754 |
| 16 | 0.136414 | 0.136195 |

Sequential reference time: **1.418018 seconds**.

### Speedup Results

Speedup measures how much faster a parallel implementation executes compared with the sequential baseline.

\[
Speedup=\frac{Sequential\ Time}{Parallel\ Time}
\]

| Threads | Pthreads | OpenMP |
|---:|---:|---:|
| 1 | 1.009× | 1.018× |
| 2 | 1.974× | 1.976× |
| 4 | 3.951× | 3.940× |
| 6 | 5.905× | 5.890× |
| 16 | 10.395× | 10.412× |

### Parallel Efficiency

Efficiency indicates how effectively the available threads are utilised.

\[
Efficiency=\frac{Speedup}{Threads}\times100
\]

| Threads | Pthreads | OpenMP |
|---:|---:|---:|
| 1 | 100.91% | 101.77% |
| 2 | 98.70% | 98.78% |
| 4 | 98.77% | 98.51% |
| 6 | 98.41% | 98.16% |
| 16 | 64.97% | 65.07% |

## 7. Comparison and Discussion

### Execution Time Behaviour

Both Pthreads and OpenMP reduce execution time as the number of threads increases.

At sixteen threads:

- Pthreads completes in 0.136414 seconds.
- OpenMP completes in 0.136195 seconds.

The difference between the two implementations is very small.

### Effect of Increasing Threads

Performance improves significantly when moving from one thread to six threads.

However, the efficiency decreases at sixteen threads. This indicates that additional threads do not always result in proportional performance gains.

Possible contributing factors include:

- Thread scheduling overhead.
- Shared hardware resources.
- Memory bandwidth limitations.
- Synchronization and reduction overhead.

### Pthreads and OpenMP

Pthreads gives the programmer direct control over thread creation, workload assignment and synchronization.

OpenMP provides a simpler programming approach through compiler directives and built-in parallel constructs.

The measured results show very similar performance for both approaches.

## 8. Graphical Results

The experimental graphs are stored in the `images/` directory.

| Graph | Purpose |
|---|---|
| `execution_time_vs_threads.png` | Shows runtime changes with thread count |
| `speedup_vs_threads.png` | Compares achieved speedup |
| `efficiency_vs_threads.png` | Shows parallel efficiency |
| `performance_comparison_charts.png` | Combines the performance measurements |

The remaining images document the execution of individual Pthreads and OpenMP programs, including synchronization and benchmark outputs.

## 9. Compilation and Running Instructions

All programs can be compiled using GCC in the WSL2 Ubuntu environment.

### Pthreads

```bash
gcc -O2 -pthread src/pthreads/thread1.c -o thread1
./thread1
```

Performance benchmark:

```bash
gcc -O2 -pthread src/pthreads/pthread_perf.c -o pthread_perf
./pthread_perf
```

### OpenMP

```bash
gcc -O2 -fopenmp src/openmp/omp1.c -o omp1
./omp1
```

Performance benchmark:

```bash
gcc -O2 -fopenmp src/openmp/omp_perf.c -o omp_perf
./omp_perf
```

### Sequential

```bash
gcc -O2 src/sequential/sequential.c -o sequential
./sequential
```

### Regenerating Graphs

```bash
python3 scripts/generate_charts.py
```

## 10. Folder Organisation

```text
PGC-2/
│
├── README.md
├── .gitignore
│
├── src/
│   ├── pthreads/
│   │   ├── thread1.c
│   │   ├── thread2.c
│   │   ├── thread_sum.c
│   │   ├── race.c
│   │   ├── mutex.c
│   │   └── pthread_perf.c
│   │
│   ├── openmp/
│   │   ├── omp1.c
│   │   ├── omp_sum.c
│   │   ├── omp_race.c
│   │   ├── omp_critical.c
│   │   ├── omp_barrier.c
│   │   └── omp_perf.c
│   │
│   └── sequential/
│       └── sequential.c
│
├── images/
│   ├── Performance graphs
│   └── Execution screenshots
│
└── scripts/
    └── generate_charts.py
```

## 11. Learning Outcomes

Through this experiment, the following concepts were studied:

- Thread lifecycle and management.
- Parallel task distribution.
- Shared-memory concurrency.
- Data races and synchronization.
- Mutex-based mutual exclusion.
- OpenMP critical sections and barriers.
- Performance measurement and scalability.
- Differences between low-level and directive-based multithreading.

## 12. Final Conclusion

The experiment demonstrated how multithreading can improve the execution speed of computationally intensive tasks.

Both Pthreads and OpenMP achieved substantial improvements over the sequential implementation. At sixteen threads, the measured speedup was approximately 10.4× for both approaches.

The practical implementations also highlighted that parallel performance depends not only on the number of threads but also on synchronization, scheduling and hardware resources.

Pthreads offers detailed control over thread operations, whereas OpenMP makes parallel programming more convenient with a simpler programming model.

Overall, the experiment provided practical exposure to concurrent programming, thread synchronization and performance analysis.

---

**Course:** Parallel and GPU Computing Lab

**Experiment:** 2 – Multithreaded Programming

**Languages and Frameworks:** C, Pthreads and OpenMP

**Workload:** One Billion Numerical Iterations
