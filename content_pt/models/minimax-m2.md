---
title: MiniMax M2
name: MiniMax M2
slug: minimax-m2
subtitle: O modelo aberto de 230B da MiniMax que ativa só 10B de parâmetros, com preço pensado para agentes e programação
description: O modelo aberto de 230B da MiniMax que ativa só 10B de parâmetros, com preço pensado para agentes e programação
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

O MiniMax M2 é um modelo de mistura de especialistas esparsa com 230 bilhões de parâmetros no total e só cerca de 10 bilhões ativos por token. Esse tamanho ativo pequeno o mantém rápido e barato de servir, e a MiniMax cobra na API 0,30 dólar por milhão de tokens de entrada e 1,20 por milhão de saída. Ele foi feito para programação e fluxos de agentes, incluindo longas cadeias de chamadas de ferramentas e raciocínio entre as etapas. Os pesos estão no Hugging Face sob uma licença do tipo MIT, e versões posteriores como M2.1 e M2.5 partem dele.
