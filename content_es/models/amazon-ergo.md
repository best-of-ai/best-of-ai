---
title: 'Amazon Ergo'
name: 'Amazon Ergo'
slug: 'amazon-ergo'
subtitle: 'El primer modelo de pesos abiertos de Amazon, un MoE de 1,1 billones de parámetros pensado para ingeniería de software y agentes de larga duración'
description: 'El primer modelo de pesos abiertos de Amazon, un MoE de 1,1 billones de parámetros pensado para ingeniería de software y agentes de larga duración'
company: 'amazon'
model_type: 'Code'
logo_url: ''
product_url: 'https://aws.amazon.com/products/ergo/'
price: 'Free'
rank: 7
release_date: '2026-12-01'
param_count: '1.1T (MoE, 55B active)'
context_window_tokens: 1000000
modality: [text]
open_weight: true
license: 'Amazon Ergo Open-Weights License'
input_price_usd_per_m: 1
output_price_usd_per_m: 3
api_available: true
access_methods: [Self-hosted, API]
runs_at_home: false
platforms: ['Amazon Bedrock', 'Hugging Face']
date: '2026-12-17'
tags: [llm, coding, agentic, open-weights, moe]
extra_model_types: ['Reasoning']
i18n_source: 'e8866a0a9fc4'
---

Amazon lanzó Ergo el 1 de diciembre de 2026 en AWS re:Invent como un modelo de razonamiento de pesos abiertos para ingeniería de software y agentes que trabajan durante mucho tiempo. Es un modelo de mezcla de expertos con 1,1 billones de parámetros, 55.000 millones de ellos activos por token, y una ventana de contexto de 1 millón de tokens con hasta 128.000 de salida. Los pesos se descargan gratis con la licencia Amazon Ergo Open-Weights, que permite el uso comercial pero no es una licencia de código abierto según la OSI. En Amazon Bedrock cuesta 1 dólar por millón de tokens de entrada y 3 por millón de salida, y AWS indica unos 400 tokens de salida por segundo. Los benchmarks de la propia Amazon lo sitúan primero entre los modelos de pesos abiertos de EE. UU. en sus pruebas de código, mientras que Kimi K3.1 Pro puntúa más alto en algunas pruebas públicas.
