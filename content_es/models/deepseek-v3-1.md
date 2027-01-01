---
title: DeepSeek-V3.1
name: DeepSeek-V3.1
slug: deepseek-v3-1
subtitle: El modelo híbrido de DeepSeek que funciona en modo de razonamiento y de respuesta directa con los mismos pesos
description: El modelo híbrido de DeepSeek que funciona en modo de razonamiento y de respuesta directa con los mismos pesos
company: deepseek
model_type: Language
logo_url: ''
product_url: https://api-docs.deepseek.com/news/news250821
price: Free
rank: 7
release_date: '2025-08-21'
param_count: 671B (37B active)
context_window_tokens: 128000
modality:
- text
open_weight: true
license: MIT
input_price_usd_per_m: 0.56
output_price_usd_per_m: 1.68
api_available: true
access_methods:
- API
- Self-hosted
- Chat UI
runs_at_home: false
platforms:
- Hugging Face
- DeepSeek API
- OpenRouter
date: '2026-12-31'
tags:
- llm
- open-weight
- reasoning
- hybrid-thinking
- mixture-of-experts
extra_model_types:
- Reasoning
i18n_source: 'f2258d9ec53b'
---

DeepSeek-V3.1 reúne en un solo modelo de mezcla de expertos, de 671.000 millones de parámetros con 37.000 millones activos, lo que antes eran dos productos: el modelo de chat V3 y el de razonamiento R1. Un interruptor elige entre modo de razonamiento y modo directo: en la API, deepseek-chat es el modo rápido y deepseek-reasoner el de razonamiento, y en la app aparece como un botón DeepThink. DeepSeek dice que el modo de razonamiento responde más rápido que R1-0528 y maneja mejor el uso de herramientas y las tareas de agentes. La ventana de contexto es de 128K tokens, los pesos usan la licencia MIT y el precio de la API desde septiembre de 2025 es de unos 0,56 $ por millón de tokens de entrada y 1,68 $ por millón de salida.
