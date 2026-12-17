---
title: 'Qwen4-35B-A3B'
name: 'Qwen4-35B-A3B'
slug: 'qwen4-35b-a3b'
subtitle: 'Alibaba''s open-weight Qwen4 model, a multimodal MoE with 35B total and about 3.8B active parameters'
description: 'Alibaba''s open-weight Qwen4 model, a multimodal MoE with 35B total and about 3.8B active parameters'
company: 'alibaba'
model_type: 'Multimodal'
logo_url: ''
product_url: 'https://huggingface.co/blog/qwen4'
price: 'Free'
rank: 6
release_date: '2026-12-04'
param_count: '35B (MoE, 3.8B active)'
context_window_tokens: 1000000
modality: [text, image, video]
open_weight: true
license: 'Apache-2.0'
api_available: false
access_methods: [Self-hosted]
runs_at_home: true
platforms: ['Hugging Face']
date: '2026-12-17'
tags: [llm, multimodal, open-weights, moe, small-model]
---

Qwen4-35B-A3B is the first open-weight model in Alibaba's Qwen4 line, released in early December 2026 under the Apache-2.0 license. It is a natively multimodal mixture-of-experts model with 256 routed experts, about 35 billion parameters and about 3.8 billion active per token. It takes text, images and video as input and has a 1 million token native context window. It mixes Gated DeltaNet layers with Qwen Sparse Attention and has adjustable reasoning effort. Hugging Face lists day-0 support in transformers, llama.cpp, vLLM, SGLang and MLX, and community reports show quantized builds running on a single consumer GPU.
