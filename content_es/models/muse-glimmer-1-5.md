---
title: 'Muse Glimmer 1.5'
name: 'Muse Glimmer 1.5'
slug: 'muse-glimmer-1-5'
subtitle: 'El modelo multimodal denso de 30B y pesos abiertos de Meta para trabajo agéntico y de código en local, ahora con entrada de vídeo'
description: 'El modelo multimodal denso de 30B y pesos abiertos de Meta para trabajo agéntico y de código en local, ahora con entrada de vídeo'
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
i18n_source: 'd6826b56ba7f'
---

Meta lanzó Muse Glimmer 1.5 el 18 de diciembre de 2026 con licencia Apache 2.0. Es un modelo denso de 30.000 millones de parámetros que acepta imágenes y vídeo y funciona en un Mac o un PC con una sola GPU de consumo. Meta dice que supera con claridad a Muse Glimmer 1.0 en trabajo agéntico y de código, con menos llamadas a herramientas y razonamientos más cortos, y conserva el esfuerzo de razonamiento de low a xhigh. Las versiones INT4 y NVFP4 caben con un contexto de 1 millón de tokens en unos 22 GiB de memoria. Los pesos, las variantes cuantizadas y los drafters DFlash-2 están en Hugging Face y dev.meta.ai, y Meta también publicó el paquete de código abierto muse-inference.
