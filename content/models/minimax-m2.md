---
title: 'MiniMax M2'
name: 'MiniMax M2'
slug: 'minimax-m2'
subtitle: 'MiniMax''s open 230B model that activates only 10B parameters, priced for agent and coding work'
description: 'MiniMax''s open 230B model that activates only 10B parameters, priced for agent and coding work'
company: 'minimax-ai'
model_type: 'Language'
logo_url: ''
product_url: 'https://www.minimax.io/news/minimax-m2'
price: 'Free'
rank: 7
release_date: '2025-10-27'
param_count: '230B (10B active)'
modality: [text]
open_weight: true
license: 'MIT'
input_price_usd_per_m: 0.3
output_price_usd_per_m: 1.2
api_available: true
access_methods: [API, Self-hosted, 'Chat UI']
runs_at_home: false
platforms: ['Hugging Face', 'MiniMax API', OpenRouter, 'NVIDIA NIM']
date: '2026-12-31'
tags: [llm, open-weight, coding, agentic, mixture-of-experts]
extra_model_types: [Code]
---

MiniMax M2 is a sparse mixture-of-experts model with 230 billion parameters in total and only about 10 billion active per token. That small active size keeps it fast and cheap to serve, and MiniMax prices its API at $0.30 per million input tokens and $1.20 per million output tokens. It was built for coding and agent workflows, including long chains of tool calls and thinking between steps. The weights are on Hugging Face under an MIT-style license, and later releases such as M2.1 and M2.5 build on it.
