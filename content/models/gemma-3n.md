---
title: 'Gemma 3n'
name: 'Gemma 3n'
slug: 'gemma-3n'
subtitle: 'Google''s open on-device multimodal Gemma, with 2B and 4B effective sizes for phones and laptops'
description: 'Google''s open on-device multimodal Gemma, with 2B and 4B effective sizes for phones and laptops'
company: 'google-deepmind'
model_type: 'Multimodal'
logo_url: ''
product_url: 'https://ai.google.dev/gemma/docs/gemma-3n'
price: 'Free'
rank: 6
release_date: '2025-06-26'
param_count: 'E2B and E4B'
modality: [text, image, audio, video]
open_weight: true
license: 'Gemma License'
api_available: true
access_methods: [API, Self-hosted]
runs_at_home: true
platforms: ['Hugging Face', 'Google AI Studio', Ollama, Kaggle]
date: '2026-12-31'
tags: [multimodal, on-device, open-weight, mobile, efficient]
---

Gemma 3n is the Gemma generation built to run on phones, tablets and laptops. It comes in two sizes, E2B and E4B, whose raw parameter counts are about 5 and 8 billion but which run with the memory footprint of 2 and 4 billion parameter models thanks to a nested MatFormer design and per-layer embeddings that can be kept off the accelerator. It takes text, images, audio and video as input and produces text, handles speech recognition and translation, and supports 140 languages for text. Google released the weights in June 2025 under the Gemma license.
