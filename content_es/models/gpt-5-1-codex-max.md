---
title: GPT-5.1-Codex-Max
name: GPT-5.1-Codex-Max
slug: gpt-5-1-codex-max
subtitle: El modelo Codex de OpenAI entrenado para seguir trabajando a lo largo de varias ventanas de contexto en tareas largas de programación
description: El modelo Codex de OpenAI entrenado para seguir trabajando a lo largo de varias ventanas de contexto en tareas largas de programación
company: openai
model_type: Code
logo_url: ''
product_url: https://openai.com/index/gpt-5-1-codex-max/
price: Paid
rank: 6
release_date: '2025-11-19'
param_count: Undisclosed
context_window_tokens: 400000
modality:
- text
- code
open_weight: false
license: Proprietary
input_price_usd_per_m: 1.25
output_price_usd_per_m: 10
api_available: true
access_methods:
- API
- Chat UI
runs_at_home: false
platforms:
- Codex
- OpenAI API
date: '2026-12-31'
tags:
- coding
- agentic
- long-running
- api
- codex
i18n_source: '7ee2eb42055b'
---

GPT-5.1-Codex-Max es la versión de GPT-5.1 que OpenAI creó para sesiones largas de programación con agentes en Codex. Su novedad principal es la compactación: cuando una tarea llena la ventana de contexto, el modelo recorta su propio historial y continúa, de modo que un mismo trabajo puede extenderse a millones de tokens y muchas horas. Se lanzó el 19 de noviembre de 2025 en la CLI de Codex, la extensión para IDE, la nube y la revisión de código, y después llegó a la Responses API a 1,25 $ por millón de tokens de entrada y 10 $ por millón de salida, con una ventana de contexto de 400.000 tokens. La documentación de la API de OpenAI lo marca ahora como retirado a favor de modelos Codex más nuevos.
