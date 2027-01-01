---
title: 'HunyuanImage 3.0'
name: 'HunyuanImage 3.0'
slug: 'hunyuanimage-3'
subtitle: 'Tencent''s 80B open image model, a native multimodal MoE that is among the largest open image generators'
description: 'Tencent''s 80B open image model, a native multimodal MoE that is among the largest open image generators'
company: 'tencent'
model_type: 'Image Generation'
logo_url: ''
product_url: 'https://github.com/Tencent-Hunyuan/HunyuanImage-3.0'
price: 'Free'
rank: 6
release_date: '2025-09-28'
param_count: '80B (13B active)'
modality: [text, image]
open_weight: true
license: 'Tencent Hunyuan Community License'
api_available: true
access_methods: [API, Self-hosted]
runs_at_home: false
platforms: ['Hugging Face', GitHub, 'Tencent Cloud']
date: '2026-12-31'
tags: [image-generation, open-weight, mixture-of-experts, multimodal, tencent]
extra_model_types: [Multimodal]
---

HunyuanImage 3.0 is Tencent's open-source image generation model, released at the end of September 2025. Instead of the usual diffusion transformer, it is a native multimodal autoregressive model: one mixture-of-experts network with 80 billion parameters and about 13 billion active per token that handles both language understanding and image creation. Tencent presents it as the largest open image model at release, with strong prompt following, knowledge-based reasoning about what to draw, and good text rendering. The weights and code are public under the Tencent Hunyuan Community License, and running it needs several high-memory GPUs.
