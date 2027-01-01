---
title: 'Qwen3-Next'
name: 'Qwen3-Next'
slug: 'qwen3-next'
subtitle: 'Alibaba''s open 80B model that activates only about 3B parameters per token'
description: 'Alibaba''s open 80B model that activates only about 3B parameters per token'
company: 'alibaba'
model_type: 'Language'
logo_url: ''
product_url: 'https://qwen.ai/'
price: 'Free'
rank: 6
release_date: '2025-09-10'
param_count: '80B (3B active)'
context_window_tokens: 262144
modality: [text]
open_weight: true
license: 'Apache 2.0'
api_available: true
access_methods: [API, Self-hosted]
runs_at_home: true
platforms: ['Hugging Face', 'Alibaba Cloud', ModelScope]
date: '2026-12-31'
tags: [llm, open-weight, mixture-of-experts, efficient, long-context]
extra_model_types: [Reasoning]
---

Qwen3-Next is an experimental architecture from Alibaba that mixes linear attention with standard attention and a very sparse mixture-of-experts layer. The open release has 80 billion parameters in total and activates about 3 billion for each token, and it comes in Instruct and Thinking versions under the Apache 2.0 license. Alibaba says it trained at a small fraction of the cost of Qwen3-32B and runs several times faster on long inputs, with a native context of 262,144 tokens. It served as a preview of the design used in later Qwen generations.
