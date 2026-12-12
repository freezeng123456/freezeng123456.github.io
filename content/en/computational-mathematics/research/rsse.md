---
title: Rotationally Symmetric Stein Estimators
description: Bandwidth-stable high-order stochastic differentiation for smoothed PINNs
lang: en
translation: computational-mathematics/research/rsse
tags:
  - computational-mathematics
  - PINN
  - Monte-Carlo
---

[Variance Stable Gaussian Smoothing Estimator for Arbitrary High-order Derivatives](https://arxiv.org/abs/2611.19909) · arXiv:2611.19909v1 · November 15, 2026

## Problem

Randomized smoothing can replace a high-order derivative in a physics-informed neural network by an expectation involving function values and a Stein weight. This avoids the explicit construction of a high-order automatic-differentiation tensor. The Stein weight, however, contains a factor of order $t^{-p}$ for a derivative of order $p$. If lower-order Taylor terms are not cancelled exactly, their contribution is amplified as the smoothing bandwidth $t$ approaches zero.

The standard two-point antithetic construction is effective for several second-order operators, but it does not provide enough degrees of freedom to remove every Taylor mode below a general derivative of order three or higher.

## Main insight

Let $\omega=\exp(2\pi i/N)$. For one Gaussian direction $\xi$, evaluate an analytic network at the complex phases

$$
x+t\omega^j\xi,\qquad j=0,\ldots,N-1,
$$

and subtract $u(x)$ from each value before applying the weights $\omega^{-jp}$. This centering matters when $N=p$. All the weights then equal one, so the constant term would survive the average. For $N\ge p$, the weighted increments cancel orders 1 through $p-1$ and retain order $p$.

Under local analyticity and the bounded measurable extension in Assumption 4, [Theorem 5](https://arxiv.org/html/2611.19909v1#Thmtheorem5) gives

$$
\mathbb E[\mathcal E_{\alpha,t,N}u]
=\partial^\alpha u+O(t^N),\qquad
\operatorname{Var}(\mathcal E_{\alpha,t,N}u)
=V_\alpha(u)+O(t^N),
$$

where the leading variance $V_\alpha(u)$ is independent of $t$. The distinction from an ordinary antithetic estimator is therefore not only a higher-order bias expansion. It is the removal of the bandwidth singularity from the leading variance term.

## Algorithmic structure

1. Fix a target multi-index $\alpha$, set $p=|\alpha|$, and choose $N\ge p$.
2. Draw $\xi\sim\mathcal N(0,I)$ for each Monte Carlo sample.
3. Evaluate the network at the $N$ rotationally symmetric complex phases.
4. Average the increments $u(x+t\omega^j\xi)-u(x)$ with weights $\omega^{-jp}$ and divide by $t^p$.
5. Multiply by the multivariate Hermite weight and average over samples.
6. Insert the estimator into the PINN residual, together with an exact boundary parameterization or a Leibniz expansion when required.

## Results in the November preprint

[Table 2](https://arxiv.org/html/2611.19909v1#S5.T2) covers nine polyharmonic problems ($\Delta^k$, $k=2,3,4$). [Table 3](https://arxiv.org/html/2611.19909v1#S5.T3) covers six fourth- and sixth-order Cahn–Hilliard problems. Both studies use $d=5,10,20$, a 1,200-second training budget and five seeds. Each stochastic method uses the bandwidth that minimizes its mean final relative $L^2$ error on the validation set.

RSSE had the lowest mean error among the methods that completed each of the 15 comparisons. AutoDiff ran out of memory for $k=4$ in 20 dimensions. The following three rows show the biharmonic case ($k=2$).

| Dimension |     RSSE | Antithetic | AutoDiff |
| --------: | -------: | ---------: | -------: |
|         5 | 0.005765 |    0.02553 |  0.09579 |
|        10 | 0.004285 |    0.05403 |  0.04391 |
|        20 |  0.01178 |    0.03715 |  0.04876 |

### Earlier experimental results

RSSE was evaluated on triharmonic and biharmonic problems in dimensions $d=20,50,100$, and on a sixth-order nonlinear Cahn-Hilliard problem in dimensions $d=5,10,20$. Under this earlier protocol, it attained lower relative $L^2$ errors than the tuned antithetic baseline in each of these settings.

For the biharmonic experiments, the mean relative errors of RSSE were approximately
$1.10\times10^{-2}$, $7.17\times10^{-3}$, and $4.29\times10^{-3}$ for the three dimensions. The corresponding baseline errors were approximately
$1.55\times10^{-2}$, $9.83\times10^{-3}$, and $7.35\times10^{-3}$.

![[assets/research/rsse-k4.png]]

## Scope

- The analysis assumes an analytic continuation of the network to a complex neighborhood. Implementations therefore use an entire activation function.
- Complex evaluation increases the cost of one forward pass. The observed benefit arises from variance control and a wider usable bandwidth range, not from a universal reduction in wall-clock time.
- The empirical comparison concerns the stated PDEs, architectures, and sampling budgets. It does not establish superiority for arbitrary differential operators or neural networks.

## Relation to the apolarity project

[[en/computational-mathematics/research/apolarity|Apolarity-Guided Taylor Jets]] seek the shortest deterministic directional schedule for one exact mixed derivative. RSSE instead removes low-order modes from a stochastic smoothing estimator. Both use roots of unity, complex directions, and Taylor coefficient extraction, but they solve different optimization problems.
