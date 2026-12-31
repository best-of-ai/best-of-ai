---
title: 'Hy4.1 Flash'
name: 'Hy4.1 Flash'
slug: 'hy4-1-flash'
subtitle: 'Tencent''s open-weight 220B multimodal MoE with 12B active parameters and a 1M token context'
description: 'Tencent''s open-weight 220B multimodal MoE with 12B active parameters and a 1M token context'
company: 'tencent'
model_type: 'Multimodal'
logo_url: ''
product_url: 'https://huggingface.co/tencent/Hy4.1-flash'
price: 'Free'
rank: 6
release_date: '2026-12-24'
param_count: '220B (MoE, 12B active)'
context_window_tokens: 1048576
modality: [text, image]
open_weight: true
license: 'Tencent Hy License'
api_available: false
access_methods: [Self-hosted]
runs_at_home: false
platforms: ['Hugging Face', 'ModelScope', 'Tencent Yuanbao', 'WorkBuddy']
date: '2026-12-26'
tags: [llm, multimodal, open-weights, moe, computer-use]
extra_model_types: ['Code']
---

Tencent released Hy4.1 Flash as open weights on December 24, 2026, with an INT4 build alongside it. It has 220 billion total parameters, including 64 billion Engram parameters, and 12 billion active per token. It takes text and image input, produces text and has a context window of 1,048,576 tokens. Tencent says it scores 74.9 percent on OSWorld 2.1 computer use, up 6.8 points from Hy4 Flash, and it improves on Hy4 for front-end work, SVGs and visual design. The weights are on Hugging Face, ModelScope and AtomGit under the Tencent Hy License, and the model is available in Tencent's WorkBuddy.
