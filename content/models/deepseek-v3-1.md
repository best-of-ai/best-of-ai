---
title: 'DeepSeek-V3.1'
name: 'DeepSeek-V3.1'
slug: 'deepseek-v3-1'
subtitle: 'DeepSeek''s hybrid model that runs in thinking and non-thinking modes from one set of weights'
description: 'DeepSeek''s hybrid model that runs in thinking and non-thinking modes from one set of weights'
company: 'deepseek'
model_type: 'Language'
logo_url: ''
product_url: 'https://api-docs.deepseek.com/news/news250821'
price: 'Free'
rank: 7
release_date: '2025-08-21'
param_count: '671B (37B active)'
context_window_tokens: 128000
modality: [text]
open_weight: true
license: 'MIT'
input_price_usd_per_m: 0.56
output_price_usd_per_m: 1.68
api_available: true
access_methods: [API, Self-hosted, 'Chat UI']
runs_at_home: false
platforms: ['Hugging Face', 'DeepSeek API', OpenRouter]
date: '2026-12-31'
tags: [llm, open-weight, reasoning, hybrid-thinking, mixture-of-experts]
extra_model_types: [Reasoning]
---

DeepSeek-V3.1 combines what used to be two products, the chat model V3 and the reasoning model R1, in one 671 billion parameter mixture-of-experts model with 37 billion active. A switch picks between thinking and non-thinking mode: in the API, deepseek-chat is the fast mode and deepseek-reasoner is the thinking mode, and the app exposes it as a DeepThink button. DeepSeek says thinking mode answers faster than R1-0528 and handles tool use and agent tasks better. The context window is 128K tokens, the weights use the MIT license, and API pricing from September 2025 is about $0.56 per million input tokens and $1.68 per million output tokens.
