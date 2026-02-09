---
title: "SmolLlama"
date: 2024-07-01
draft: false
description: "130M-parameter Llama-based instruct model trained on FineWeb, Alpaca, and Ultrafeedback."
tags: ["PyTorch", "DPO", "SFT", "FineWeb", "Alpaca"]
weight: 2
---

## 🦙 Project Overview

**SmolLlama** is a 130M-parameter Llama-based instruct model developed and trained from scratch using PyTorch for text generation and reasoning.

## 🚀 Training Pipeline

Executed a three-stage training pipeline:
1. **Pretraining:** FineWeb (15M texts).
2. **Instruction Tuning:** Alpaca.
3. **Reward Alignment:** Ultrafeedback DPO.

## 💻 Tech Stack

- **Framework:** PyTorch, Transformers.
- **Optimization:** Implemented distributed training with `torchrun` on dual H100 GPUs.
- **Result:** Achieved stable convergence with 1.1B parameters processed efficiently.

## 🔗 Repository

[View on GitHub](https://github.com/d4nish01/smalllama)
