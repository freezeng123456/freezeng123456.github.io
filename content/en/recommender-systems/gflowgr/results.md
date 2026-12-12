---
title: Reading the GFlowGR results against the right baseline
description: Reported hit rates, trajectory ablations and the cost of training
lang: en
translation: 推荐系统理论/gflowgr/结果与分析
tags:
  - GFlowGR
  - recommender-systems
  - generative-recommendation
---

## Hold LETTER and Beauty fixed

In [Table 2](https://arxiv.org/pdf/2506.16114v3#page=7), the top-five hit rate rose from 3.44% for SFT to 4.33% for GFlowGR-TB. The gain is **0.89 percentage points**, or **25.9% relative**. Against S-DPO, the absolute gain narrows to 0.43 percentage points.

These are the authors’ results. R denotes hit rate and N denotes NDCG. The study used seeds 42, 43 and 44.

| Method     |    R@5 |   R@10 |    N@5 |   N@10 |
| ---------- | -----: | -----: | -----: | -----: |
| SFT        | 0.0344 | 0.0540 | 0.0227 | 0.0290 |
| S-DPO      | 0.0390 | 0.0607 | 0.0259 | 0.0336 |
| GFlowGR-DB | 0.0407 | 0.0630 | 0.0266 | 0.0337 |
| GFlowGR-TB | 0.0433 | 0.0672 | 0.0286 | 0.0363 |

## Which change mattered?

[Tables 3 and 4](https://arxiv.org/pdf/2506.16114v3#page=8) isolate two comparisons on LETTER and Beauty.

- **Adding trajectories.** A single positive trajectory gave R@5 of 0.0423. Augmentation raised it to 0.0433, a gain of 0.10 percentage points. This explains only part of the gap to SFT.
- **Combining rewards.** A plain sum yielded 0.0433, a learned weighted sum 0.0446 and a deeper network 0.0399. The extra depth did not help in this setting.

## What was the production comparison?

[Section 5](https://arxiv.org/pdf/2506.16114v3#page=10) measures cost relative to single-sample SFT. GFlowGR and GRPO used 80 times as many samples as SFT. GFlowGR cost about 2.1 times as much to train as SFT. Separately, the authors reported a 0.43% increase in total revenue in a 15-day test that divided 10% of traffic equally between two groups. Revenue and benchmark hit rate measure different outcomes.

These experiments have not been independently rerun here. See the [[en/recommender-systems/gflowgr/reproduction|release checks]] and [[en/recommender-systems/gflowgr/method|loss derivation]].
