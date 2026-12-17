---
title: 'Amazon Ergo'
name: 'Amazon Ergo'
slug: 'amazon-ergo'
subtitle: 'Amazon''s first open-weight model, a 1.1 trillion parameter MoE built for software engineering and long-running agents'
description: 'Amazon''s first open-weight model, a 1.1 trillion parameter MoE built for software engineering and long-running agents'
company: 'amazon'
model_type: 'Code'
logo_url: ''
product_url: 'https://aws.amazon.com/products/ergo/'
price: 'Free'
rank: 7
release_date: '2026-12-01'
param_count: '1.1T (MoE, 55B active)'
context_window_tokens: 1000000
modality: [text]
open_weight: true
license: 'Amazon Ergo Open-Weights License'
input_price_usd_per_m: 1
output_price_usd_per_m: 3
api_available: true
access_methods: [Self-hosted, API]
runs_at_home: false
platforms: ['Amazon Bedrock', 'Hugging Face']
date: '2026-12-17'
tags: [llm, coding, agentic, open-weights, moe]
extra_model_types: ['Reasoning']
---

Amazon released Ergo on December 1, 2026 at AWS re:Invent as an open-weight reasoning model for software engineering and long-running agent work. It is a mixture-of-experts model with 1.1 trillion parameters, 55 billion of them active per token, and a 1 million token context window with up to 128,000 output tokens. Weights are free to download under the Amazon Ergo Open-Weights License, which allows commercial use but is not an OSI open-source license. On Amazon Bedrock it costs $1 per million input tokens and $3 per million output tokens, and AWS lists about 400 output tokens per second. Amazon's own benchmarks rank it first among U.S. open-weight models on its coding tests, while Kimi K3.1 Pro scores higher on some public ones.
