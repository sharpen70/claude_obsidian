---
source: papers/Embarrassingly Simple Self-Distillation Improves Code Generation
tags:
  - topic/self-distillation
  - decoding
  - code-generation
  - LLM-theory
type: concept
---

# Precision-Exploration Conflict

代码生成中 LLM decoding 的核心矛盾，由 [[papers/Embarrassingly Simple Self-Distillation Improves Code Generation]] 提出。

## 定义

在代码生成的 token 序列中，不同位置对 decoding 温度的需求截然相反：

- **Locks（锁定位置）**：需要高精度、低温度。例如：
  - 关键 API 名称（`torch.nn.functional.cross_entropy` 不能写错）
  - 语法结构（括号、缩进）
  - 已确定的算法步骤

- **Forks（分叉位置）**：需要多样性、高温度。例如：
  - 算法选择（BFS vs DFS）
  - 变量命名
  - 实现策略的早期决策

## 问题

单一全局温度 $T$ 无法同时满足两类位置的需求：
- $T$ 低 → Locks 精确，但 Forks 缺乏探索，陷入局部最优
- $T$ 高 → Forks 多样，但 Locks 引入噪声，产生错误

## SSD 的解法

[[papers/Embarrassingly Simple Self-Distillation Improves Code Generation]] 中的 SSD 方法通过 fine-tuning 实现**非对称分布重塑**：
- 在 Locks 位置：压缩低概率尾部（support compression），提高精度
- 在 Forks 位置：保留有效多样性（within-support reshaping）

关键：这种重塑只能通过训练实现，**不能**通过推理时调整温度复现。

## 相关概念

- [[concepts/]] — 知识蒸馏
- [[concepts/]] — Temperature Sampling
- [[reading-notes/ssd-code-generation-2026]]
