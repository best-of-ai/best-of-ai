---
title: 'Qwen4-35B-A3B'
name: 'Qwen4-35B-A3B'
slug: 'qwen4-35b-a3b'
subtitle: 'El modelo abierto Qwen4 de Alibaba, un MoE multimodal con 35.000 millones de parámetros totales y unos 3.800 millones activos'
description: 'El modelo abierto Qwen4 de Alibaba, un MoE multimodal con 35.000 millones de parámetros totales y unos 3.800 millones activos'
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

Qwen4-35B-A3B es el primer modelo de pesos abiertos de la línea Qwen4 de Alibaba, publicado a principios de diciembre de 2026 con licencia Apache-2.0. Es un modelo de mezcla de expertos nativamente multimodal con 256 expertos enrutados, unos 35.000 millones de parámetros y unos 3.800 millones activos por token. Acepta texto, imágenes y vídeo como entrada y tiene una ventana de contexto nativa de 1 millón de tokens. Combina capas Gated DeltaNet con Qwen Sparse Attention y permite ajustar el esfuerzo de razonamiento. Hugging Face indica soporte desde el primer día en transformers, llama.cpp, vLLM, SGLang y MLX, y hay informes de la comunidad de versiones cuantizadas funcionando en una sola GPU de consumo.
