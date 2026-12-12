---
title: How GFlowGR allocates probability across items
description: From a single interaction to multiple identifier trajectories, their rewards and the released training code
lang: en
translation: 推荐系统理论/gflowgr
tags:
  - GFlowGR
  - recommender-systems
  - generative-recommendation
---

A user might like several items, but the log contains only one click. Supervised fine-tuning directly rewards the tokens of that item. How should a model allocate probability to the other items it could recommend?

[GFlowGR](https://arxiv.org/abs/2506.16114v3) treats the generation of one item identifier as a trajectory. Training keeps the observed item and samples alternatives for the same history. The target probability of each complete identifier is proportional to its terminal reward. At inference the model still decodes one token at a time.

![Illustrative trajectories share a prefix and branch toward two terminal rewards.](assets/diagrams/gflowgr/en/trajectory-flow.svg)

If the only two valid items have rewards 3 and 1, trajectory balance gives them probabilities $3/4$ and $1/4$. In a larger catalog the target ratio remains $3:1$, but the two probabilities can sum to less than one. A training sample covers only part of the catalog.

## Reading guide

- [[en/recommender-systems/gflowgr/method|How does one reward constrain several tokens?]] Derive detailed and trajectory balance and count the sampled paths.
- [[en/recommender-systems/gflowgr/results|How large was the reported gain?]] Hold LETTER and Beauty fixed and compare the two objectives with SFT and S-DPO.
- [[en/recommender-systems/gflowgr/reproduction|What does the released script run?]] Check sampling, indices, initialization and tensor shapes against the paper.

These notes draw on [Wang et al., SIGIR 2026](https://arxiv.org/pdf/2506.16114v3) and the [official repository](https://github.com/Applied-Machine-Learning-Lab/SIGIR26_GFlowGR). The numbers come from the paper. The code review was static and did not include model training.
