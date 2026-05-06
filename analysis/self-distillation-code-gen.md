---
date: '2026-04-14'
papers:
  - papers/Embarrassingly Simple Self-Distillation Improves Code Generation
tags:
  - topic/self-distillation
  - code-generation
  - self-distillation
  - analysis
type: analysis
---

# Self-Distillation for Code Generation — 分析

- 日期：2026-04-14
- 核心论文：[[papers/Embarrassingly Simple Self-Distillation Improves Code Generation]]

## 核心主张

SSD 证明了一件反直觉的事：**模型不需要"正确答案"就能从自身输出中学习提升**。传统 self-improvement 方法（STaR、ReST）依赖 verifier 筛选正确解，而 SSD 直接用原始采样输出做 SFT，效果同样显著。

## 方法本质

SSD 的本质不是"学习正确解法"，而是**重塑 token 概率分布**：

```
原始分布 P_base(x)
    ↓ 高温采样 + fine-tune
重塑后分布 P_ssd(x)
    - Locks 位置：尾部被压缩，精度提升
    - Forks 位置：有效多样性被保留
```

这解释了为什么：
1. 乱码训练数据也有效（分布重塑不依赖内容正确性）
2. 仅调温度无法复现（需要训练改变权重）
3. pass@5 > pass@1 提升（多样性未被牺牲）

## 与相关方法对比

| 方法 | 需要 Verifier | 需要 Teacher | 需要 RL | 数据质量要求 |
|------|:---:|:---:|:---:|:---:|
| SSD | ✗ | ✗ | ✗ | 低（自采样即可）|
| STaR / ReST | ✓ | ✗ | ✗ | 高（需筛选正确解）|
| RLHF / GRPO | ✓ | ✗ | ✓ | 中（需奖励信号）|
| Knowledge Distillation | ✗ | ✓ | ✗ | 中（需 teacher）|

SSD 的基础设施成本最低，适合快速迭代。

## 实验结论摘要

- Qwen3-30B-Instruct: 42.4% → 55.3% pass@1（LiveCodeBench v6）
- 难题增益 > 简单题增益
- 跨模型泛化（Qwen + Llama，多规模）
- 训练/推理温度乘法组合

## 开放问题

> [!gap] 未解决的问题
> 1. **最优超参数选取**：训练温度和 truncation 如何系统性搜索？
> 2. **任务泛化性**：数学、推理等非代码任务是否同样有效？
> 3. **迭代 SSD**：多轮自蒸馏是否持续有效，还是会退化？
> 4. **与 RL 叠加**：SSD + GRPO 的组合效果如何？
> 5. **乱码边界**：完全随机输出是否也有效？边界在哪？

## 研究价值判断

**高价值**。方法极简、理论清晰、结果显著。"精确-探索冲突"框架（[[concepts/precision-exploration-conflict]]）对理解 LLM decoding 有独立价值，不局限于代码任务。

适合作为 post-training pipeline 的基础组件。
