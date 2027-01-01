---
title: 'Nemotron Nano 2'
name: 'Nemotron Nano 2'
slug: 'nemotron-nano-2'
subtitle: 'NVIDIA''s small open reasoning model built on a hybrid Mamba-Transformer for faster long outputs'
description: 'NVIDIA''s small open reasoning model built on a hybrid Mamba-Transformer for faster long outputs'
company: 'nvidia'
model_type: 'Reasoning'
logo_url: ''
product_url: 'https://research.nvidia.com/labs/adlr/NVIDIA-Nemotron-Nano-2/'
price: 'Free'
rank: 5
release_date: '2025-08-18'
param_count: '9B and 12B'
context_window_tokens: 128000
modality: [text]
open_weight: true
license: 'NVIDIA Open Model License'
api_available: true
access_methods: [API, Self-hosted]
runs_at_home: true
platforms: ['Hugging Face', 'NVIDIA NIM']
date: '2026-12-31'
tags: [llm, open-weight, reasoning, mamba, efficient]
extra_model_types: [Language]
---

Nemotron Nano 2 is a family of small reasoning models from NVIDIA, with a 9 billion parameter chat model distilled from a 12 billion parameter base. It replaces most self-attention layers with Mamba-2 layers, which keeps generation fast when the model writes long chains of thought: NVIDIA reports up to six times the throughput of Qwen3-8B on reasoning workloads, with accuracy at or above it. It handles a 128K token context on a single GPU, lets you cap the thinking budget at run time, and ships with much of its pretraining data under the NVIDIA Open Model License.
