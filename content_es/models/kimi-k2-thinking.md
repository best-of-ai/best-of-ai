---
title: Kimi K2 Thinking
name: Kimi K2 Thinking
slug: kimi-k2-thinking
subtitle: El modelo de razonamiento abierto de Moonshot, de un billón de parámetros, que encadena cientos de llamadas a herramientas
description: El modelo de razonamiento abierto de Moonshot, de un billón de parámetros, que encadena cientos de llamadas a herramientas
company: moonshot-ai
model_type: Reasoning
logo_url: ''
product_url: https://moonshotai.github.io/Kimi-K2/thinking.html
price: Free
rank: 7
release_date: '2025-11-06'
param_count: 1T (32B active)
context_window_tokens: 256000
modality:
- text
open_weight: true
license: Modified MIT
input_price_usd_per_m: 0.6
output_price_usd_per_m: 2.5
api_available: true
access_methods:
- API
- Self-hosted
- Chat UI
runs_at_home: false
platforms:
- Hugging Face
- Kimi API
- OpenRouter
- NVIDIA NIM
date: '2026-12-31'
tags:
- llm
- open-weight
- reasoning
- agentic
- mixture-of-experts
extra_model_types:
- Code
i18n_source: '3dba5a54892f'
---

Kimi K2 Thinking es la versión de razonamiento de Kimi K2. Mantiene el diseño de mezcla de expertos de un billón de parámetros con 32.000 millones activos y una ventana de contexto de 256K tokens, y añade cadenas largas de razonamiento intercaladas con el uso de herramientas. Moonshot dice que puede encadenar entre 200 y 300 llamadas a herramientas seguidas sin intervención humana, y por eso rindió bien en los benchmarks de búsqueda y programación con agentes en su lanzamiento. Los pesos usan precisión INT4 nativa gracias al entrenamiento consciente de la cuantización, lo que redujo la descarga a unos 594 GB y duplicó la velocidad de generación. Se publican con una licencia MIT modificada, y los proveedores externos cobran unos 0,60 $ por millón de tokens de entrada y 2,50 $ por millón de salida.
