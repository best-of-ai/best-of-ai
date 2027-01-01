---
title: Kimi K2 Thinking
name: Kimi K2 Thinking
slug: kimi-k2-thinking
subtitle: O modelo de raciocínio aberto da Moonshot, de um trilhão de parâmetros, que encadeia centenas de chamadas de ferramentas
description: O modelo de raciocínio aberto da Moonshot, de um trilhão de parâmetros, que encadeia centenas de chamadas de ferramentas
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

O Kimi K2 Thinking é a versão de raciocínio do Kimi K2. Ele mantém o desenho de mistura de especialistas com um trilhão de parâmetros, 32 bilhões ativos e janela de contexto de 256K tokens, e acrescenta longas cadeias de raciocínio intercaladas com o uso de ferramentas. A Moonshot diz que ele consegue executar de 200 a 300 chamadas de ferramentas seguidas sem orientação humana, e por isso foi bem nos benchmarks de busca e programação com agentes no lançamento. Os pesos usam precisão INT4 nativa, vinda de um treinamento ciente da quantização, o que reduziu o download para cerca de 594 GB e dobrou a velocidade de geração. Saem sob uma licença MIT modificada, e hospedagens de terceiros cobram cerca de 0,60 dólar por milhão de tokens de entrada e 2,50 por milhão de saída.
