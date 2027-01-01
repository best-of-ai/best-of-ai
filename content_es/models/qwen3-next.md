---
title: Qwen3-Next
name: Qwen3-Next
slug: qwen3-next
subtitle: El modelo abierto de 80B de Alibaba que activa solo unos 3B de parámetros por token
description: El modelo abierto de 80B de Alibaba que activa solo unos 3B de parámetros por token
company: alibaba
model_type: Language
logo_url: ''
product_url: https://qwen.ai/
price: Free
rank: 6
release_date: '2025-09-10'
param_count: 80B (3B active)
context_window_tokens: 262144
modality:
- text
open_weight: true
license: Apache 2.0
api_available: true
access_methods:
- API
- Self-hosted
runs_at_home: true
platforms:
- Hugging Face
- Alibaba Cloud
- ModelScope
date: '2026-12-31'
tags:
- llm
- open-weight
- mixture-of-experts
- efficient
- long-context
extra_model_types:
- Reasoning
i18n_source: 'a51cb552e0b1'
---

Qwen3-Next es una arquitectura experimental de Alibaba que combina atención lineal con atención estándar y una capa de mezcla de expertos muy dispersa. El lanzamiento abierto tiene 80.000 millones de parámetros en total y activa unos 3.000 millones por token, y sale en versiones Instruct y Thinking con licencia Apache 2.0. Alibaba dice que se entrenó con una fracción pequeña del coste de Qwen3-32B y que funciona varias veces más rápido con entradas largas, con un contexto nativo de 262.144 tokens. Sirvió como avance del diseño usado en generaciones posteriores de Qwen.
