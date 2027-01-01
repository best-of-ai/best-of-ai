---
title: Qwen3-Next
name: Qwen3-Next
slug: qwen3-next
subtitle: O modelo aberto de 80B da Alibaba que ativa só cerca de 3B de parâmetros por token
description: O modelo aberto de 80B da Alibaba que ativa só cerca de 3B de parâmetros por token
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

O Qwen3-Next é uma arquitetura experimental da Alibaba que combina atenção linear, atenção padrão e uma camada de mistura de especialistas bem esparsa. A versão aberta tem 80 bilhões de parâmetros no total e ativa cerca de 3 bilhões por token, com versões Instruct e Thinking sob a licença Apache 2.0. A Alibaba diz que o treinamento custou uma fração pequena do Qwen3-32B e que ele roda várias vezes mais rápido em entradas longas, com contexto nativo de 262.144 tokens. Serviu de prévia do desenho usado nas gerações seguintes do Qwen.
