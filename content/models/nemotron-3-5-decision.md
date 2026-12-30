---
title: 'Nemotron 3.5 Decision'
name: 'Nemotron 3.5 Decision'
slug: 'nemotron-3-5-decision'
subtitle: 'NVIDIA''s first decision model, an open 8B model that returns probabilities for a set of choices instead of text'
description: 'NVIDIA''s first decision model, an open 8B model that returns probabilities for a set of choices instead of text'
company: 'nvidia'
model_type: 'Language'
logo_url: ''
product_url: 'https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/'
price: 'Free'
rank: 5
release_date: '2026-12-15'
param_count: '8B'
context_window_tokens: 128000
modality: [text]
open_weight: true
license: 'OpenMDW-1.1'
api_available: false
access_methods: [Self-hosted]
runs_at_home: true
platforms: ['Hugging Face']
date: '2026-12-17'
tags: [decision-model, open-weights, agents, small-model]
---

Nemotron 3.5 Decision is NVIDIA's open, customizable decision model, released December 15, 2026. It has about 8.5 billion parameters, is built on Ministral 3 and takes up to 128K tokens of input. It reads a state, a question and a list of options at once and returns a probability for every option without generating any text. NVIDIA positions it for bounded agent decisions such as tool routing, safety checks and triage, and says it is the fastest model between 5 and 10 billion parameters on Hugging Face. The weights are released under the OpenMDW-1.1 license and can be fine-tuned on your own data.
