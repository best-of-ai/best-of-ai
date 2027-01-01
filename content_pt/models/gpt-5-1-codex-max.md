---
title: GPT-5.1-Codex-Max
name: GPT-5.1-Codex-Max
slug: gpt-5-1-codex-max
subtitle: O modelo Codex da OpenAI treinado para continuar trabalhando por várias janelas de contexto em tarefas longas de programação
description: O modelo Codex da OpenAI treinado para continuar trabalhando por várias janelas de contexto em tarefas longas de programação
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

O GPT-5.1-Codex-Max é a versão do GPT-5.1 que a OpenAI criou para sessões longas de programação com agentes no Codex. A principal novidade é a compactação: quando uma tarefa enche a janela de contexto, o modelo enxuga o próprio histórico e segue em frente, de modo que um mesmo trabalho pode se estender por milhões de tokens e muitas horas. Foi lançado em 19 de novembro de 2025 na CLI do Codex, na extensão para IDE, na nuvem e na revisão de código, e depois chegou à Responses API a 1,25 dólar por milhão de tokens de entrada e 10 por milhão de saída, com janela de contexto de 400.000 tokens. A documentação da API da OpenAI agora o marca como desativado em favor de modelos Codex mais novos.
