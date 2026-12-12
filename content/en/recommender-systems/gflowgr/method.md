---
title: Trajectories, rewards and flow balance in GFlowGR
description: Deriving the two losses on a prefix tree and accounting for the observed item
lang: en
translation: 推荐系统理论/gflowgr/方法框架
tags:
  - GFlowGR
  - recommender-systems
  - generative-recommendation
---

## One identifier, one path

For a fixed context $U$, item $v$ has the ordered identifier $(t_1,\ldots,t_L)$. Start at the empty prefix $s_0$. The state $s_l=(t_1,\ldots,t_l)$ has next-token probability $p_l=P_{\mathrm{GR}}(t_{l+1}\mid U,s_l)$ along the sampled path. Multiplying these probabilities gives the probability of trajectory $\tau$.

Removing the last token recovers the unique parent, so the backward probability is one. A shared prefix cancels when taking the ratio of two path probabilities. In the [[en/recommender-systems/gflowgr/index|two-item example]], the final transition alone determines that ratio.

## How many trajectories enter the loss?

[Algorithm 1](https://arxiv.org/pdf/2506.16114v3#page=5) keeps one observed item and adds $K$ sampled items, giving $N=1+K$ trajectories. The sampler can use logged impressions, random items, a collaborative model or the current generator. The paper's default curriculum starts with items that receive low collaborative scores and gradually raises the difficulty.

Each item receives a terminal reward $R=r_a+r_c+r_{\mathrm{sim}}$. These terms capture observed behavior, predicted relevance and the number of identifier tokens matching the positive item **at the same positions**. Those positions need not be consecutive. Even without a logged action, an item can earn reward through the other terms.

## What does each loss constrain?

Write $F_l=F(s_l)$, with initial flow $F_0=Z$ and terminal flow $F_L=R(s_L)$. For positive flows, probabilities and rewards, [equations (5)–(6)](https://arxiv.org/pdf/2506.16114v3#page=6) give

$$
\begin{aligned}
\mathcal L_{\mathrm{DB}}(\tau)
&=\sum_{l=0}^{L-1}\big[\log F_l+\log p_l-\log F_{l+1}\big]^2,\\
\mathcal L_{\mathrm{TB}}(\tau)
&=\left[\log Z+\sum_{l=0}^{L-1}\log p_l-\log R(s_L)\right]^2.
\end{aligned}
$$

Detailed balance (DB) constrains each transition. If every residual vanishes, multiplying $F_lp_l=F_{l+1}$ along the path yields $Z\prod_l p_l=R(s_L)$. Trajectory balance (TB) imposes that equality directly. Two intermediate log errors can cancel even when the path residual is zero.

Training retains the next-token cross-entropy for the observed item and adds either DB or TB over all trajectories.

$$
\mathcal L=\mathcal L_{\mathrm{GR}}(U,v)
+\lambda\sum_{n=1}^{N}\mathcal L_{\mathrm{GFN}}(\tau_n).
$$

Setting $K=0$ leaves one positive trajectory. To recover pure SFT, set $\lambda=0$ and keep the rest of the training setup fixed.

Continue to [[en/recommender-systems/gflowgr/results|reported results]] or [[en/recommender-systems/gflowgr/reproduction|code and reproduction checks]].
