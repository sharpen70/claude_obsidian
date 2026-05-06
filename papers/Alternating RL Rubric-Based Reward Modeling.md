---
type: paper
title: "Alternating Reinforcement Learning for Rubric-Based Reward Modeling in Non-Verifiable LLM Post-Training"
year: 2026
venue: arXiv
tags:
  - topic/verifier-design
  - verifier
  - rubric
  - alternating-RL
status: skim
url: https://arxiv.org/abs/2602.01511
date_published: 2026-02
confidence: medium
---

# Alternating RL for Rubric-Based Reward Modeling

## 核心思路

将 **rubric 生成** 视为 latent action，**联合优化** generator（做任务）与 judge（rubric + 评分），通过交替 RL。

## 与 RaR 的差异

RaR 中 rubric 由 prompting 得到；本文让 judge 通过 RL **学习生成** rubric，形成闭环。

## 意义

回应"[[LLM-as-judge bias]]"问题：不再把 judge 当作静态评分器，而是与 policy **协同进化**。

## 相关

- [[rubric as reward]]
- [[Rubrics as Rewards RL Beyond Verifiable Domains]]
