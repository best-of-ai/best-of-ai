---
title: 'Amazon Ergo'
name: 'Amazon Ergo'
slug: 'amazon-ergo'
subtitle: 'O primeiro modelo de pesos abertos da Amazon, um MoE de 1,1 trilhão de parâmetros feito para engenharia de software e agentes de longa duração'
description: 'O primeiro modelo de pesos abertos da Amazon, um MoE de 1,1 trilhão de parâmetros feito para engenharia de software e agentes de longa duração'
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

A Amazon lançou o Ergo em 1º de dezembro de 2026 na AWS re:Invent, como um modelo de raciocínio de pesos abertos para engenharia de software e trabalho de agentes de longa duração. É um modelo de mistura de especialistas com 1,1 trilhão de parâmetros, 55 bilhões deles ativos por token, e janela de contexto de 1 milhão de tokens com até 128.000 de saída. Os pesos podem ser baixados de graça sob a Amazon Ergo Open-Weights License, que permite uso comercial, mas não é uma licença de código aberto pela definição da OSI. No Amazon Bedrock custa 1 dólar por milhão de tokens de entrada e 3 por milhão de saída, e a AWS indica cerca de 400 tokens de saída por segundo. Os benchmarks da própria Amazon o colocam em primeiro entre os modelos de pesos abertos dos EUA nos testes de código, enquanto o Kimi K3.1 Pro pontua mais alto em alguns testes públicos.
