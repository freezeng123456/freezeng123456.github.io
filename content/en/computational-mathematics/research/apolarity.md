---
title: Apolarity-Guided Taylor Jets
description: Waring-optimal directional schedules for prescribed mixed derivatives
lang: en
translation: computational-mathematics/research/apolarity
tags:
  - computational-mathematics
  - automatic-differentiation
  - algebraic-geometry
---

[Waring Decomposition of Derivatives and Its Applications](https://github.com/freezeng123456/apolarity/blob/b0d01f0d674a754a5a9f4516e2f1f54b3fa8a1df/docs/paper/jsc_paper_main.pdf) · October 26, 2026 manuscript · [Code and data](https://github.com/freezeng123456/apolarity)

## Problem

Nested automatic differentiation builds an increasingly deep derivative graph for a prescribed mixed derivative of order $p$. Taylor-mode automatic differentiation can propagate a truncated jet along one direction, but this observation leaves a combinatorial question: which directions recover the target mixed derivative exactly, and what is the minimum number of such directions?

## Main insight

The directional Taylor coefficient

$$
T_p(x;v)=\frac1{p!}\frac{d^p}{d\tau^p}u(x+\tau v)\bigg|_{\tau=0}
$$

is a homogeneous polynomial of degree $p$ in the direction $v$. Expressing a prescribed mixed derivative as a linear combination of $T_p(x;v_r)$ is equivalent to expressing the associated monomial $z^\alpha$ as a sum of $p$th powers of linear forms. This is a Waring decomposition.

If the active exponents are ordered as $a_0\le\cdots\le a_n$, the complex Waring rank gives the minimum number of directions:

$$
R_{\mathbb C}(z^\alpha)=\prod_{j=1}^{n}(a_j+1).
$$

A roots-of-unity construction attains this rank and produces an executable schedule of complex directions.

## Waring decomposition of derivatives (WDD)

For **one mixed partial**, WDD extracts Taylor coefficients along roots-of-unity directions. The rank above counts the directions required over the complex field. For **a PDE residual**, several derivatives can share real directions. The KdV and KP-II experiments use fixed linear combinations of real directional coefficients and standard reverse-mode differentiation for parameter gradients.

### Equal-update comparison with STDE++

Each method completed the same number of Adam updates on V100 GPUs. The table shows mean training times in seconds and mean final relative $L^2$ errors over five paired seeds. Each speedup is the mean of the five paired STDE++/WDD time ratios.

| PDE    | Updates | WDD (s) | STDE++ (s) | WDD error | STDE++ error | Speedup |
| ------ | ------: | ------: | ---------: | --------: | -----------: | ------: |
| 1D KdV |  25,000 | 1,123.8 |    1,614.9 |  0.004955 |     0.004954 |   1.44× |
| 2D KdV |  20,000 | 1,217.1 |    1,972.6 |  0.001020 |     0.001020 |   1.62× |
| KP-II  |  20,000 |   913.1 |    1,205.6 |   0.03726 |      0.04052 |   1.32× |

For both KdV problems, WDD and STDE++ reached nearly identical mean errors. WDD required less training time. The [KP-II archive](https://github.com/freezeng123456/apolarity/blob/b0d01f0d674a754a5a9f4516e2f1f54b3fa8a1df/results/kp_fp32_v100_20261021/README.md) contains seven seed pairs. The paper reports five selected after inspection of the initial curves, so the KP-II row describes that subset.

## Earlier experiments with a fixed time budget

```text
multi-index
  -> active exponents
  -> roots-of-unity Waring schedule
  -> directional Taylor jets
  -> weighted exact derivative
  -> custom reverse rule
  -> parameter-gradient training
```

The forward pass propagates Taylor coefficients through linear layers and the recurrence for $\sinh$ up to order $p$. A custom reverse rule differentiates the resulting derivative evaluation with respect to the network parameters.

- The computed derivative values and parameter gradients agree with nested automatic differentiation in the reported validation tests.
- For mixed derivatives with repeated indices, the complex Waring schedule can use fewer directions than real polarization. For square-free derivatives, both constructions require $2^{p-1}$ directions, so the complex construction has no directional-count advantage in that case.
- Under a common network width, a common 1200-second budget, and five random seeds, the complex-$\sinh$ model attained the lowest mean relative $L^2$ error in the 12 reported PDE configurations. The test set covers polyharmonic, radial-chirp, and lossy-Maxwell problems.

![[assets/research/apolarity-chirp.png]]

## Scope

The construction is an exact backend for one prescribed monomial derivative. It is not a universal acceleration for sums of operators such as the Laplacian or $\Delta^m$. A shorter algebraic schedule also does not imply a proportional wall-clock improvement, because complex arithmetic, batching, numerical precision, and memory layout affect the measured cost.

The earlier fixed-time experiments provide evidence for the complex-$\sinh$ representation under the reported settings. They do not isolate the Waring schedule as the sole cause of the accuracy gain. Matched-parameter, runtime, and peak-memory comparisons remain necessary for that attribution.
