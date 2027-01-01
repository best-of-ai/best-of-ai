---
title: 'Kimi K2 Thinking'
name: 'Kimi K2 Thinking'
slug: 'kimi-k2-thinking'
subtitle: 'Moonshot''s open trillion-parameter reasoning model that chains hundreds of tool calls'
description: 'Moonshot''s open trillion-parameter reasoning model that chains hundreds of tool calls'
company: 'moonshot-ai'
model_type: 'Reasoning'
logo_url: ''
product_url: 'https://moonshotai.github.io/Kimi-K2/thinking.html'
price: 'Free'
rank: 7
release_date: '2025-11-06'
param_count: '1T (32B active)'
context_window_tokens: 256000
modality: [text]
open_weight: true
license: 'Modified MIT'
input_price_usd_per_m: 0.6
output_price_usd_per_m: 2.5
api_available: true
access_methods: [API, Self-hosted, 'Chat UI']
runs_at_home: false
platforms: ['Hugging Face', 'Kimi API', OpenRouter, 'NVIDIA NIM']
date: '2026-12-31'
tags: [llm, open-weight, reasoning, agentic, mixture-of-experts]
extra_model_types: [Code]
---

Kimi K2 Thinking is the reasoning version of Kimi K2. It keeps the one trillion parameter mixture-of-experts design with 32 billion active and a 256K token context window, and adds long chains of thinking interleaved with tool use. Moonshot says it can run 200 to 300 tool calls in a row without human steering, which is why it did well on agentic search and coding benchmarks at launch. The weights use native INT4 precision from quantization-aware training, which cut the download to roughly 594 GB and doubled generation speed. They are released under a modified MIT license, and third-party hosts charge about $0.60 per million input tokens and $2.50 per million output tokens.
