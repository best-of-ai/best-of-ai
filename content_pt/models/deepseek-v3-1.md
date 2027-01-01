---
title: DeepSeek-V3.1
name: DeepSeek-V3.1
slug: deepseek-v3-1
subtitle: O modelo híbrido da DeepSeek, que roda em modo de raciocínio e modo direto com os mesmos pesos
description: O modelo híbrido da DeepSeek, que roda em modo de raciocínio e modo direto com os mesmos pesos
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

O DeepSeek-V3.1 junta num só modelo de mistura de especialistas, de 671 bilhões de parâmetros com 37 bilhões ativos, o que antes eram dois produtos: o modelo de chat V3 e o de raciocínio R1. Uma chave escolhe entre modo de raciocínio e modo direto: na API, deepseek-chat é o modo rápido e deepseek-reasoner é o de raciocínio, e o app o expõe como um botão DeepThink. A DeepSeek diz que o modo de raciocínio responde mais rápido que o R1-0528 e lida melhor com uso de ferramentas e tarefas de agentes. A janela de contexto é de 128K tokens, os pesos usam a licença MIT e o preço da API desde setembro de 2025 é de cerca de 0,56 dólar por milhão de tokens de entrada e 1,68 por milhão de saída.
