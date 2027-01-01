---
title: HunyuanImage 3.0
name: HunyuanImage 3.0
slug: hunyuanimage-3
subtitle: El modelo de imágenes abierto de 80B de Tencent, un MoE multimodal nativo entre los mayores generadores de imágenes abiertos
description: El modelo de imágenes abierto de 80B de Tencent, un MoE multimodal nativo entre los mayores generadores de imágenes abiertos
company: tencent
model_type: Image Generation
logo_url: ''
product_url: https://github.com/Tencent-Hunyuan/HunyuanImage-3.0
price: Free
rank: 6
release_date: '2025-09-28'
param_count: 80B (13B active)
modality:
- text
- image
open_weight: true
license: Tencent Hunyuan Community License
api_available: true
access_methods:
- API
- Self-hosted
runs_at_home: false
platforms:
- Hugging Face
- GitHub
- Tencent Cloud
date: '2026-12-31'
tags:
- image-generation
- open-weight
- mixture-of-experts
- multimodal
- tencent
extra_model_types:
- Multimodal
i18n_source: '47cc1a36e544'
---

HunyuanImage 3.0 es el modelo de generación de imágenes de código abierto de Tencent, lanzado a finales de septiembre de 2025. En lugar del habitual transformador de difusión, es un modelo autorregresivo multimodal nativo: una sola red de mezcla de expertos con 80.000 millones de parámetros y unos 13.000 millones activos por token que se encarga tanto de entender el lenguaje como de crear la imagen. Tencent lo presenta como el mayor modelo de imágenes abierto en su lanzamiento, con buena fidelidad al prompt, razonamiento basado en conocimiento sobre qué dibujar y buen texto dentro de las imágenes. Los pesos y el código son públicos con la Tencent Hunyuan Community License, y ejecutarlo requiere varias GPU con mucha memoria.
