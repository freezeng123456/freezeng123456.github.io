---
title: Reconstructing the NKA curves and measuring two-node STMG scaling
description: A comparison of 64 Burgers trajectories and MPI timings for up to 16 ranks, with separate one-rank and sequential baselines
lang: en
translation: computational-mathematics/knowledge-notes/time-parallelization/reproduction-progress-2026-11-11
tags:
  - parallel-in-time
  - reproducible-computing
  - distributed-computing
---

With identical starting vectors, the nearest Kronecker approximation (NKA) saved at most one iteration over Jacobian averaging at $\nu=0.02$. The larger gain in Figure 3.14 remains unexplained. In a separate experiment, space–time multigrid (STMG) solved a 512-slab problem in **29.108 seconds** on 16 MPI ranks. This gave **15.35×** speedup over one-rank STMG and **7.29×** over sequential time stepping.

The [journal article](https://doi.org/10.1017/S0962492924000072) labels these experiments Figure 3.14 and Table 4.1. The preprint uses [Figure 3.19, p. 47](https://arxiv.org/pdf/2503.13526#page=47) and [Table 4.3, p. 95](https://arxiv.org/pdf/2503.13526#page=95), respectively.

## Figure 3.14 — How much does the starting vector matter?

At $\nu=0.02$ and $T=1.3$, switching from a uniform random start to a coarse-grid trajectory reduced the iteration count from 14 to 10 **for both methods**. Giving only NKA the better start would misattribute that four-iteration gain to its weights.

The paper specifies fine and coarse mesh widths of $1/200$ and $1/20$, two viscosities and two time horizons. This reconstruction uses 200 time steps on each horizon, initial data $u(x,0)=\sin(2\pi x)$ and zero forcing. The [[en/computational-mathematics/knowledge-notes/time-parallelization/reproduction-progress-2026-11-10|November 10 baseline]] instead fixed the time step at $0.01$.

The four starting vectors are two random draws (MT19937, seed 5489), the initial sine wave repeated in every time slab, and the interpolated coarse trapezoidal trajectory. Each pair of solves shares its starting vector. The stopping criterion is a maximum absolute error of at most $10^{-6}$ against a converged all-at-once Newton solution, with a 100-iteration cap. “Diverged” means the maximum absolute update exceeded $10^5$.

### Iterations on 200 distinct periodic nodes

| $\nu$ | $T$ | Starting vector    | Averaging |      NKA |
| ----: | --: | ------------------ | --------: | -------: |
|  0.02 | 1.3 | Uniform $[0,1]$    |        14 |       14 |
|  0.02 | 1.3 | Uniform $[-1,1]$   |        16 |       15 |
|  0.02 | 1.3 | Repeated sine wave |        12 |       12 |
|  0.02 | 1.3 | Coarse trajectory  |        10 |       10 |
|  0.02 | 0.7 | Uniform $[0,1]$    |        11 |       11 |
|  0.02 | 0.7 | Uniform $[-1,1]$   |        10 |       10 |
|  0.02 | 0.7 | Repeated sine wave |         9 |        9 |
|  0.02 | 0.7 | Coarse trajectory  |         7 |        7 |
| 0.002 | 1.3 | Uniform $[0,1]$    |  Diverged | Diverged |
| 0.002 | 1.3 | Uniform $[-1,1]$   |  Diverged | Diverged |
| 0.002 | 1.3 | Repeated sine wave |  Diverged |       71 |
| 0.002 | 1.3 | Coarse trajectory  |        50 |       64 |
| 0.002 | 0.7 | Uniform $[0,1]$    |  Diverged | Diverged |
| 0.002 | 0.7 | Uniform $[-1,1]$   |        38 |       42 |
| 0.002 | 0.7 | Repeated sine wave |        21 |       19 |
| 0.002 | 0.7 | Coarse trajectory  |        27 |       23 |

At $\nu=0.002$ and $T=1.3$, NKA converged in 71 iterations from the repeated sine wave while averaging diverged. Starting from the coarse trajectory reversed the advantage, with 50 iterations for averaging and 64 for NKA. Repeating all 32 trajectories on a 201-node grid that includes both periodic endpoints brought the total to **64 runs**. In those same two comparisons, averaging diverged while NKA took 67 iterations, then averaging took 50 and NKA took 60.

### Why the weights stay close to one

Let $u_j$ be the coarse solution at time level $j$, $\bar u$ its time average, $n$ the number of coarse spatial nodes and $h$ their spacing. For centered periodic differences, the diffusion and convection parts of the Jacobian are orthogonal in the Frobenius inner product. Minimizing the squared Frobenius distance between $J(u_j)$ and $\phi_j J(\bar u)$ gives

$$
\phi_j=\frac{12n\nu^2/h^2+u_j^\top\bar u}{12n\nu^2/h^2+\bar u^\top\bar u}.
$$

The diffusion term appears in both numerator and denominator. At $\nu=0.02$ the weights range from about 0.956 to 1.054 across both horizons. Reducing viscosity tenfold reduces the common term by a factor of 100. The weights then span about 0.488 to 1.582. Direct matrix traces agree with the formula, and three independent linear solves agree on the update.

The [original EPS files](https://arxiv.org/src/2503.13526) place the two methods' initial markers at the same coordinates for each horizon. That observation leaves the exact starting vector, time step and error measure unresolved. The [archived trajectories](https://github.com/freezeng123456/ActaPinT-Python/tree/8e185973ac792fcbc722a4dc6020cab658141535/docs/data/reproduction-2026-11-11) record solution errors, update sizes and residuals separately so that these observables can be compared directly.

## Table 4.1 — What does a speedup of 15.35× measure?

The solver follows the three-dimensional discretization in [Gander and Neumüller, Example 6.1](https://www.unige.ch/~gander/Preprints/SpaceTimeMG.pdf). Each rank holds a contiguous group of time slabs and the full spatial mesh of 49,152 tetrahedra with 7,471 interior vertices. The time discretization is dG(3) with $\Delta t=0.1$. A V(1,1) cycle uses unit time damping and spatial Gauss–Seidel damping of 1.285. Neighboring ranks exchange time boundaries and merge in pairs on coarse levels until one rank solves the final slab.

The SCNet runs used one core per rank on Hygon C86 7185 processors. A single rank used one node, and all larger runs used two nodes. Each configuration had one warm-up and three measured solves. Each sample records the slowest rank's elapsed time, including communication and global convergence checks. **Setup time is excluded** and recorded separately.

### Strong scaling at 512 slabs and 15,300,608 unknowns

| Ranks | Nodes | Median (s) |       Range (s) | Speedup vs one rank | Efficiency |
| ----: | ----: | ---------: | --------------: | ------------------: | ---------: |
|     1 |     1 |    446.911 | 446.516–447.005 |                1.00 |     100.0% |
|     2 |     2 |    216.078 | 215.918–216.106 |                2.07 |     103.4% |
|     4 |     2 |    106.017 | 105.944–106.110 |                4.22 |     105.4% |
|     8 |     2 |     55.253 |   55.225–55.275 |                8.09 |     101.1% |
|    16 |     2 |     29.108 |   29.095–29.212 |               15.35 |      96.0% |

![Four ranks are the first tested configuration to beat sequential time stepping on 512 slabs](assets/diagrams/pint/en/stmg-solve-times.svg)

The table compares STMG with itself as the rank count grows. Its speedup at 16 ranks is $446.911/29.108=15.35$ after rounding. Dividing by 16 gives 96.0% efficiency. Sequential time stepping with iterative spatial multigrid on the first node took **212.180 s** for the same 512 slabs, giving $212.180/29.108=7.29$ after rounding. At 216.078 seconds, two ranks still took longer than sequential stepping. Four ranks were the first tested configuration to beat it, at 106.017 seconds.

### Weak scaling at two slabs per rank

| Ranks | Slabs | MPI median (s) | Sequential MG (s) | Speedup vs sequential | Weak efficiency |
| ----: | ----: | -------------: | ----------------: | --------------------: | --------------: |
|     1 |     2 |          1.479 |             0.792 |                  0.54 |          100.0% |
|     2 |     4 |          1.892 |             1.670 |                  0.88 |           78.2% |
|     4 |     8 |          2.315 |             3.367 |                  1.45 |           63.9% |
|     8 |    16 |          2.775 |             6.017 |                  2.17 |           53.3% |
|    16 |    32 |          3.162 |            13.389 |                  4.23 |           46.8% |

Weak efficiency compares the one-rank, two-slab solve with each larger MPI solve. At 16 ranks it is $1.479/3.162\approx46.8\%$. Every solve took seven cycles, yet wall time more than doubled as work per rank stayed fixed. The paper's historical BlueGene/Q results extend to 262,144 cores. These measurements cover up to 16 ranks.

## Accuracy and reproducibility

Across ten SCNet configurations and eight separate single-host Mac configurations, all 54 timed MPI solves took seven cycles. The largest relative residual was $1.353\times10^{-9}$ and the largest relative solution error was $5.132\times10^{-9}$, both within the respective $10^{-8}$ and $10^{-7}$ limits. A small two-node test agreed with an independently assembled sparse solve to within $8.42\times10^{-12}$.

The local suite recorded **116 passes and one CUDA skip**. CI passed on Python 3.10 and 3.12 and checked MPI with one, two and four ranks. The [experiment report](https://github.com/freezeng123456/ActaPinT-Python/blob/8e185973ac792fcbc722a4dc6020cab658141535/docs/REPRODUCTION_CHECKS_2026-11-11.md) gives commands, source hashes and timing protocols. The [archived code](https://github.com/freezeng123456/ActaPinT-Python/tree/8e185973ac792fcbc722a4dc6020cab658141535) includes the numerical solvers and validation scripts.
