---
title: ActaPinT 复现进展：三维 STMG 基线与 NKA 独立验证
description: 原文空间规模的 STMG 七次收敛、NKA 方程交叉验证和数值测试修复
lang: zh
translation: en/computational-mathematics/knowledge-notes/time-parallelization/reproduction-progress-2026-11-10
tags:
  - 时间并行
  - 可复现计算
  - 数值实验
---

本次补入 Table 4.1 对应的三维有限元数值基线，在原文空间规模上得到 7 次迭代收敛；修复两个旧测试后，本机完整测试为 **113 通过、1 个 CUDA 跳过**。

代码与原始结果位于 [ActaPinT-Python 草稿 PR #1](https://github.com/freezeng123456/ActaPinT-Python/pull/1)，对应[提交 24b6cc5](https://github.com/freezeng123456/ActaPinT-Python/commit/24b6cc5bb9851b26480c48bbd0b8f1f8e5a091bb)；算法配置、对照图和运行命令见[完整报告](https://github.com/freezeng123456/ActaPinT-Python/blob/24b6cc5bb9851b26480c48bbd0b8f1f8e5a091bb/docs/REPRODUCTION_CHECKS_2026-11-10.md)。

> [!info] 2026 年 11 月 10 日的基线
> [[computational-mathematics/knowledge-notes/time-parallelization/reproduction-progress-2026-11-11|2026-11-11 已完成 NKA 从头重建与两节点扩展实验]]，本页保留前一日的基线记录。

## 三维 STMG 已形成可运行基线

Acta Table 4.1 引自 Gander–Neumüller (2016) 的 Example 6.1。本次按其离散方式实现单位立方体上的 P1 四面体有限元和时间 dG(3)，时间步长为 0.1。12 个初始四面体经四次均匀细化，得到 49,152 个单元、7,471 个内部顶点；每个时间片有 4 个时间系数。

时间方向采用多层 V-cycle 和块 Jacobi 平滑，每个时间块使用一次空间 V-cycle，空间阻尼为 1.285，前后各一次正向块 Gauss–Seidel 扫描。实现同时提供直接顺序求解器，用来检查迭代解。

| 时间步数 | 总自由度 | 迭代次数 | 最终相对残差 | 与直接顺序解的相对差 |
| -------: | -------: | -------: | -----------: | -------------------: |
|        2 |   59,768 |        7 |      1.23e-9 |              4.32e-9 |
|        4 |  119,536 |        7 |      1.12e-9 |              4.15e-9 |
|        8 |  239,072 |        7 |      1.24e-9 |              4.60e-9 |

另一个零右端、随机初始误差的实验也都需要 7 次迭代。这些本地运行完成了离散与收敛基线；时间块当前串行执行，后续分布式实验可直接复用网格、算子、误差判据和顺序参考解。

平滑器的细节会改变迭代数。在 855 个空间自由度、8 个时间步上，层次编号下的正向前后扫描需要 6 次，后平滑改成反向则需要 12 次。因此代码明确记录扫描方向，并区分阻尼 Gauss–Seidel 与 SOR，避免只用“迭代数等于 7”判断实现一致。

## NKA 的线性更新已经交叉验证

新增实现直接求解残差修正方程，并与原有“求下一步迭代解”的对角化形式、整体稀疏求解交叉比较，更新差约为 1e-14。权重还通过了 Frobenius 最小二乘的正交性检验。

完整实验包含两种黏性、两个时间区间、三种初值和两种算法，共 24 组轨迹。每一步保存最大范数、空间 L2、带网格权重的空间 L2、RMS、增量和非线性残差。

在黏性 0.02、对称随机初值下，NKA 第一次更新后的最大误差为 0.5031（T=1.3）和 0.5266（T=0.7）。原图横坐标 1 处的两个标记约为 0.03525 和 0.01630。原文没有明确纵轴的误差定义，不能直接把两组数当作同一指标。此次记录的各误差范数均未显示原图的下降幅度。

原文给出了细网格 1/200、粗网格 1/20 和粗模型使用梯形法，但没有给出这张图的完整运行设置。本次沿用时间步长 0.01，并把它明确记为复现选择。下一步需要定位 Figure 3.14 的生成脚本，核对时间步长、初始化、误差定义和粗模型设置。

旧报告中“任何对角权重都无法复现”的结论已改正：有限次坐标搜索和 Powell 优化只说明这些尝试没有匹配，不能推出全局不可能性。

## 测试现在检查数学性质

波动算子的零频率含有 Jordan 块，通用特征值求解器可能产生约 1e-7 的伪实部。测试改为检查解析 Fourier 色散关系、特征向量残差和零模态 Jordan 链。

Figure 3.10 的末端误差对舍入敏感，本机为 0.21777，论文读图值约 0.18。新增同一几何时间网格上的顺序后向 Euler 解，其离散误差为 0.01622346，用来单独检验对角化产生的误差放大。

同时修复 Newton 达到迭代上限时返回旧残差的问题，并记录 Python 3.12、NumPy 2.5.3、SciPy 1.18.1、Matplotlib 3.11.2 的数值依赖约束。

这些改动提供了后续算法比较所需的统一问题、独立参考解和可重复记录。原有粗糙源归一化与舍入尾部比较继续保留在逐章报告中。

## 第一手资料

- [Acta Numerica 2025 综述](https://doi.org/10.1017/S0962492924000072)
- [Gander–Neumüller 2016 原文](https://www.unige.ch/~gander/Preprints/SpaceTimeMG.pdf)
- [Liu–Wu NKA 原始方法，Section 3.3](https://arxiv.org/html/2108.01700#S3.SS3)
- [本次数值结果 JSON 与测试记录](https://github.com/freezeng123456/ActaPinT-Python/tree/24b6cc5bb9851b26480c48bbd0b8f1f8e5a091bb/docs/data/reproduction-2026-11-10)
