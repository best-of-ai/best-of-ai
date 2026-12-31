---
title: 'Muse Glimmer 1.5'
name: 'Muse Glimmer 1.5'
slug: 'muse-glimmer-1-5'
subtitle: 'Meta''s open 30B dense multimodal model for local agentic and coding work, now with video input'
description: 'Meta''s open 30B dense multimodal model for local agentic and coding work, now with video input'
company: 'meta-ai'
model_type: 'Multimodal'
logo_url: ''
product_url: 'https://research.meta.ai/blog/muse-glimmer-1-5'
price: 'Free'
rank: 7
release_date: '2026-12-18'
param_count: '30B'
context_window_tokens: 1048576
modality: [text, image, video]
open_weight: true
license: 'Apache-2.0'
api_available: false
access_methods: [Self-hosted]
runs_at_home: true
platforms: ['Hugging Face', 'dev.meta.ai']
date: '2026-12-26'
tags: [llm, multimodal, open-weights, agentic, on-device, apache-2.0]
extra_model_types: ['Code']
---

Meta released Muse Glimmer 1.5 on December 18, 2026 under Apache 2.0. It is a 30 billion parameter dense model that takes image and video input and runs on a Mac or a PC with one consumer GPU. Meta says it is a big step up from Muse Glimmer 1.0 in agentic and coding work, with fewer tool calls and shorter reasoning, and it keeps reasoning effort from low to xhigh. INT4 and NVFP4 builds fit a 1 million token context in about 22 GiB of memory. Weights, quantized variants and DFlash-2 drafters are on Hugging Face and dev.meta.ai, and Meta also released the open-source muse-inference package.
