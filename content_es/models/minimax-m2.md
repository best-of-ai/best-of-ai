---
title: MiniMax M2
name: MiniMax M2
slug: minimax-m2
subtitle: El modelo abierto de 230B de MiniMax que activa solo 10B de parámetros, con precio pensado para agentes y programación
description: El modelo abierto de 230B de MiniMax que activa solo 10B de parámetros, con precio pensado para agentes y programación
company: minimax-ai
model_type: Language
logo_url: ''
product_url: https://www.minimax.io/news/minimax-m2
price: Free
rank: 7
release_date: '2025-10-27'
param_count: 230B (10B active)
modality:
- text
open_weight: true
license: MIT
input_price_usd_per_m: 0.3
output_price_usd_per_m: 1.2
api_available: true
access_methods:
- API
- Self-hosted
- Chat UI
runs_at_home: false
platforms:
- Hugging Face
- MiniMax API
- OpenRouter
- NVIDIA NIM
date: '2026-12-31'
tags:
- llm
- open-weight
- coding
- agentic
- mixture-of-experts
extra_model_types:
- Code
i18n_source: '9710ddf8ba66'
---

MiniMax M2 es un modelo de mezcla de expertos dispersa con 230.000 millones de parámetros en total y solo unos 10.000 millones activos por token. Ese tamaño activo reducido lo mantiene rápido y barato de servir, y MiniMax fija el precio de su API en 0,30 $ por millón de tokens de entrada y 1,20 $ por millón de salida. Se diseñó para programación y flujos de agentes, incluidas cadenas largas de llamadas a herramientas y razonamiento entre pasos. Los pesos están en Hugging Face con una licencia de tipo MIT, y versiones posteriores como M2.1 y M2.5 parten de él.
