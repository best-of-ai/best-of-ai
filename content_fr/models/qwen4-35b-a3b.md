---
title: 'Qwen4-35B-A3B'
name: 'Qwen4-35B-A3B'
slug: 'qwen4-35b-a3b'
subtitle: 'Le modèle ouvert Qwen4 d''Alibaba, un MoE multimodal de 35 milliards de paramètres au total et environ 3,8 milliards actifs'
description: 'Le modèle ouvert Qwen4 d''Alibaba, un MoE multimodal de 35 milliards de paramètres au total et environ 3,8 milliards actifs'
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

Qwen4-35B-A3B est le premier modèle à poids ouverts de la gamme Qwen4 d'Alibaba, publié début décembre 2026 sous licence Apache-2.0. C'est un modèle à mélange d'experts nativement multimodal, avec 256 experts routés, environ 35 milliards de paramètres et environ 3,8 milliards actifs par token. Il accepte du texte, des images et de la vidéo en entrée et dispose d'une fenêtre de contexte native de 1 million de tokens. Il combine des couches Gated DeltaNet et Qwen Sparse Attention, avec un effort de raisonnement réglable. Hugging Face indique un support dès le premier jour dans transformers, llama.cpp, vLLM, SGLang et MLX, et des retours de la communauté font état de versions quantifiées qui tournent sur un seul GPU grand public.
