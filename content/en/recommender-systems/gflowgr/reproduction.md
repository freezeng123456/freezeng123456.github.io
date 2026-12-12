---
title: GFlowGR Reproduction Guide
description: Checking item indices, initialization, trajectory sampling, and loss shapes against the paper and the released code
lang: en
translation: 推荐系统理论/gflowgr/实验复现
tags:
  - GFlowGR
  - Paper-Reproduction
  - Experiment-Protocol
---

**The official example script covers only part of the study.** This static review compares [paper v3](https://arxiv.org/abs/2506.16114v3) with the [official archive](https://github.com/Applied-Machine-Learning-Lab/SIGIR26_GFlowGR/blob/658844ae40954c5ff5a8d135ce1bb70417574c4b/GFGR-public.zip). Line references use files under `GFGR-public/GenRec/LETTER-TIGER/`. No training or evaluation was run for these notes.

## Fix the evaluation protocol

[Section 4.1 and Table 2](https://arxiv.org/pdf/2506.16114v3#page=6) cover TIGER and LETTER on Beauty, Instruments, and Yelp. For each user, hold out the last interaction for testing and the penultimate interaction for validation. Build training examples from earlier interactions. Start with SFT, GFlowGR-DB, and GFlowGR-TB, holding the item codes and decoding settings fixed within each backbone. Compare the remaining baselines separately. Record Hit Rate and NDCG at 5 and 10 for seeds 42, 43, and 44, keeping individual runs and means.

## What the example script selects

| Check        | Paper                                                                                                    | Released implementation                                                                                                                                                                                                       |
| ------------ | -------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Trajectories | Algorithm 1 counts one positive and $K$ augmentations, so $N=1+K$. Section 4.3 varies $K\in\{0,1,3,5\}$. | `run_train_gfn.sh` lines 7–9 select Instruments and $K=3$. `modeling_letter.py` lines 270 and 296–299 cap $N$ at the batch size $B$.                                                                                          |
| Sampling     | Section 3.1 begins with low-scoring negatives and introduces harder examples over time.                  | `modeling_letter.py` lines 254 and 294–314 choose other items in the batch uniformly at random or by lowest collaborative score. Each random draw increases the probability of the low-score branch until it reaches its cap. |
| Loss weight  | Section 4.3 sweeps $\lambda\in\{0.01,0.1,1,10,100\}$.                                                    | Script lines 8, 30, and 34 select 0.1, 10, and 100 and enable `--reward_weigted_loss`. This flag weights losses. Table 4 studies a separate choice, learning weights for the three reward signals.                            |

With $K=0$, the positive trajectory still contributes a flow loss. Disable this term for a pure SFT baseline and record how both models were initialized.

## Check data and checkpoints

1. **Item indices.** Prepare interactions and item codes using the [LETTER data](https://github.com/HonghuiBao2000/LETTER/tree/master/data). `data.py` lines 147–150 append each file suffix to the dataset name. Script lines 27 and 46 use `.index.json` for training and `.new.index.json` for testing. Compare the mappings item by item and verify that each identifier decodes to the same item.
2. **Model initialization.** `utils.py` line 44 defines `--pretrained` with `store_false`. Passing it on script line 35 constructs `LETTER(config)` and skips the specified generator checkpoint. Omitting it activates a branch that references `LETTER.in_batch_negative_sampling` in `finetune_gfn.py` line 69. The packaged class defines only the `_new` variant. Check this binding before loading the checkpoint.
3. **Collaborative model.** `modeling_letter.py` lines 265 and 335–354 load separate weights. The archive omits the BERT4Rec checkpoint used by the example. Check item numbering and dataset version against that checkpoint.

## Check trajectory and reward pairing

Equations (5)–(7) pair each trajectory with its own terminal reward. Let $M=B N$ be the number of flattened trajectories. In `modeling_letter.py` lines 275–290, the TB log-probability sum and initial flow each have shape `[M]`. Subtracting the reshaped reward `[M,1]` broadcasts to `[M,M]`. The terminal DB term has the same risk. A subsequent mean hides the extra dimension.

Before a full run, keep one scalar per trajectory for each flow term, log-probability sum, reward, and optional weight. Compare a small batch with a trajectory-by-trajectory calculation. Record changes to the code and reduction convention before comparing values of $\lambda$.

[[en/recommender-systems/gflowgr/index\|Overview]] · [[en/recommender-systems/gflowgr/method\|Method]] · [[en/recommender-systems/gflowgr/results\|Results and analysis]]
