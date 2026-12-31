---
title: 'Qwen4-35B-A3B'
name: 'Qwen4-35B-A3B'
slug: 'qwen4-35b-a3b'
subtitle: 'Alibabas offenes Qwen4-Modell, ein multimodales MoE mit 35 Milliarden Parametern insgesamt und rund 3,8 Milliarden aktiven'
description: 'Alibabas offenes Qwen4-Modell, ein multimodales MoE mit 35 Milliarden Parametern insgesamt und rund 3,8 Milliarden aktiven'
company: 'alibaba'
model_type: 'Multimodal'
logo_url: ''
product_url: 'https://huggingface.co/blog/qwen4'
price: 'Free'
rank: 6
release_date: '2026-12-04'
param_count: '35B (MoE, 3.8B active)'
context_window_tokens: 1000000
modality: [text, image, video]
open_weight: true
license: 'Apache-2.0'
api_available: false
access_methods: [Self-hosted]
runs_at_home: true
platforms: ['Hugging Face']
date: '2026-12-17'
tags: [llm, multimodal, open-weights, moe, small-model]
i18n_source: 'ed1dbb163d9b'
---

Qwen4-35B-A3B ist das erste Open-Weight-Modell der Qwen4-Reihe von Alibaba und erschien Anfang Dezember 2026 unter der Apache-2.0-Lizenz. Es ist ein nativ multimodales Mixture-of-Experts-Modell mit 256 geroutet angesprochenen Experten, rund 35 Milliarden Parametern und etwa 3,8 Milliarden aktiven pro Token. Es nimmt Text, Bilder und Video als Eingabe an und hat ein natives Kontextfenster von 1 Million Tokens. Es kombiniert Gated-DeltaNet-Schichten mit Qwen Sparse Attention und bietet einstellbaren Reasoning-Aufwand. Laut Hugging Face gibt es von Anfang an Unterstützung in transformers, llama.cpp, vLLM, SGLang und MLX, und aus der Community liegen Berichte vor, dass quantisierte Varianten auf einer einzelnen Consumer-GPU laufen.
