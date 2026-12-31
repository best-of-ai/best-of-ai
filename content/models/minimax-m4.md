---
title: 'MiniMax M4'
name: 'MiniMax M4'
slug: 'minimax-m4'
subtitle: 'MiniMax''s largest model, a natively multimodal MoE with 2.74 trillion parameters and a 1 million token context window'
description: 'MiniMax''s largest model, a natively multimodal MoE with 2.74 trillion parameters and a 1 million token context window'
company: 'minimax-ai'
model_type: 'Multimodal'
logo_url: ''
product_url: 'https://www.minimax.io/blog/m4'
price: 'Paid'
rank: 8
release_date: '2026-12-04'
param_count: '2.74T (MoE, 66B active)'
context_window_tokens: 1000000
modality: [text, image]
open_weight: false
license: 'Proprietary'
input_price_usd_per_m: 0.8
output_price_usd_per_m: 3.1
api_available: true
access_methods: [API, Chat UI]
runs_at_home: false
platforms: ['MiniMax API Platform']
date: '2026-12-17'
tags: [llm, multimodal, frontier-model, agentic, coding]
extra_model_types: ['Reasoning']
---

MiniMax announced M4 in early December 2026 as the most capable model it has trained. It is natively multimodal, with 2.74 trillion total parameters, 66 billion active per token and a 1 million token context window. All 68 attention layers use a new sparse attention design that cuts per-token KV cache needs by 4x, and MiniMax says it trained and serves the model across several chip families, including Huawei Ascend and T-Head accelerators. The weights are not out yet: MiniMax says it will open-source them within a few weeks, after internal and third-party safety evaluations. API pricing is reported at $0.80 per million input tokens and $3.10 per million output tokens.
