---
title: Wan 2.2
name: Wan 2.2
slug: wan-2-2
subtitle: El modelo de vídeo abierto de Alibaba y el primero de vídeo con mezcla de expertos, con una versión de 5B que funciona en una RTX 4090
description: El modelo de vídeo abierto de Alibaba y el primero de vídeo con mezcla de expertos, con una versión de 5B que funciona en una RTX 4090
company: alibaba
model_type: Video Generation
logo_url: ''
product_url: https://github.com/Wan-Video/Wan2.2
price: Free
rank: 7
release_date: '2025-07-28'
param_count: 27B (14B active)
modality:
- text
- image
- video
open_weight: true
license: Apache 2.0
api_available: true
access_methods:
- API
- Self-hosted
runs_at_home: true
platforms:
- Hugging Face
- ModelScope
- ComfyUI
- Alibaba Cloud
date: '2026-12-31'
tags:
- video-generation
- open-weight
- mixture-of-experts
- text-to-video
- image-to-video
i18n_source: '76e960b41cae'
---

Wan 2.2 es el lanzamiento de generación de vídeo de código abierto de Alibaba de julio de 2025 con licencia Apache 2.0, y el primer modelo de vídeo abierto basado en una mezcla de expertos. Usa dos expertos, uno para los pasos iniciales ruidosos de la eliminación de ruido y otro para los pasos posteriores de detalle, de modo que tiene 27.000 millones de parámetros en total y solo 14.000 millones activos a la vez. La versión incluye modelos A14B de texto a vídeo y de imagen a vídeo, y un modelo híbrido de 5.000 millones de parámetros que hace clips en 720p con una sola RTX 4090. Los pesos están en Hugging Face y ModelScope, y ComfyUI lo admite de forma directa.
