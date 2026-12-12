---
title: A 3D multigrid baseline and an independent check of Figure 3.14
description: ActaPinT reproduction notes for November 10, 2026, covering serial convergence, the NKA update and two numerical tests
lang: en
translation: computational-mathematics/knowledge-notes/time-parallelization/reproduction-progress-2026-11-10
tags:
  - parallel-in-time
  - reproducible-computing
  - numerical-experiments
---

Space–time multigrid (STMG) converged in **seven V-cycles** on the three smallest problems tested at the spatial resolution of Table 4.1. In a separate experiment, three ways of computing the nearest Kronecker approximation (NKA) update agreed to about $10^{-14}$. The large gain in Figure 3.14 at $\nu=0.02$ remains unexplained.

> [!info] November 10, 2026
> This record covers [commit `24b6cc5`](https://github.com/freezeng123456/ActaPinT-Python/commit/24b6cc5bb9851b26480c48bbd0b8f1f8e5a091bb). The [[en/computational-mathematics/knowledge-notes/time-parallelization/reproduction-progress-2026-11-11|November 11 experiments]] compare both methods from identical starting vectors and measure STMG across two nodes.

## How closely does the discretization match Table 4.1?

The [Acta Numerica survey](https://doi.org/10.1017/S0962492924000072) draws Table 4.1 from [Gander and Neumüller, Example 6.1](https://www.unige.ch/~gander/Preprints/SpaceTimeMG.pdf). Four uniform refinements of 12 tetrahedra in the unit cube give 49,152 elements. With piecewise linear elements and homogeneous Dirichlet conditions, 7,471 interior vertices remain. A discontinuous Galerkin method of degree three in time uses four coefficients per vertex on each slab of width $0.1$. Two slabs therefore give $2\times4\times7{,}471=59{,}768$ unknowns.

The time V-cycle uses one block Jacobi sweep before and after coarse correction, with unit damping. Each block correction uses one spatial V-cycle with forward block Gauss–Seidel sweeps in both directions of the cycle and damping factor 1.285.

| Slabs | Unknowns | V-cycles | Relative residual | Relative difference from direct time stepping |
| ----: | -------: | -------: | ----------------: | --------------------------------------------: |
|     2 |   59,768 |        7 |           1.23e-9 |                                       4.32e-9 |
|     4 |  119,536 |        7 |           1.12e-9 |                                       4.15e-9 |
|     8 |  239,072 |        7 |           1.24e-9 |                                       4.60e-9 |

Each row uses a nonzero right-hand side. A second test with a zero right-hand side and random initial error also took seven cycles in every case. These runs executed the time blocks serially. The direct time-stepping solution checks accuracy. Measuring speedup against the paper's iterative baseline requires a separate timing experiment.

Sweep order matters. With 855 spatial unknowns and eight time steps, hierarchical ordering gave six cycles with forward sweeps throughout and twelve when only the post-sweep was reversed. Matching a cycle count alone leaves the smoother and ordering ambiguous.

## Why does the first NKA update differ from the published curve?

For the Burgers problem, the independent implementation solves for a correction to the current iterate. A global sparse solve, a diagonalized correction solve and the existing direct update of the next iterate agree on a small grid. The weights satisfy the Frobenius orthogonality condition in [Liu and Wu, Section 3.3](https://arxiv.org/html/2108.01700#S3.SS3).

The audit used $\Delta x=1/200$, $\Delta X=1/20$ and a chosen time step of $0.01$. Two viscosities, two horizons, three starting vectors and two methods produced 24 trajectories. Each records solution errors, changes between iterates and nonlinear residuals. The reference solution comes from a converged all-at-once Newton solve.

With a symmetric random start and $\nu=0.02$, the first NKA update gave maximum errors of 0.50310 at $T=1.3$ and 0.52658 at $T=0.7$. The corresponding first markers after initialization in the paper are about 0.03525 and 0.01630. The exact plotted observable is unknown. None of the error norms recorded here recovered that drop.

The paper leaves the time step, initial iterate and error definition for Figure 3.14 unspecified. Earlier coordinate and Powell searches tested a finite set of weights. Their failure to match the curve leaves open whether other weights could do so.

## What changed in the numerical tests?

- The periodic wave operator has a Jordan chain at zero. A dense eigensolver can split this mode into a spurious real pair of order $10^{-7}$. The revised test checks the Fourier dispersion relation, eigenvector residuals and the Jordan chain directly.
- The final error in Figure 3.10 was 0.21777 locally and about 0.18 in the published plot. A sequential backward Euler solve on the same geometric time grid gave a discretization error of 0.01622346, helping isolate roundoff amplification in the diagonalization.
- The Newton solver now evaluates the residual at the returned iterate even when it reaches the iteration limit.

The local suite recorded **113 passes and one CUDA skip**. The [report and commands](https://github.com/freezeng123456/ActaPinT-Python/blob/24b6cc5bb9851b26480c48bbd0b8f1f8e5a091bb/docs/REPRODUCTION_CHECKS_2026-11-10.md) and [raw results](https://github.com/freezeng123456/ActaPinT-Python/tree/24b6cc5bb9851b26480c48bbd0b8f1f8e5a091bb/docs/data/reproduction-2026-11-10) preserve the numerical environment and the individual runs.
