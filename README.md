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

Pthreads is a C library that allows programmers to create, control and
