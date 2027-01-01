---
title: Nemotron Nano 2
name: Nemotron Nano 2
slug: nemotron-nano-2
subtitle: O pequeno modelo de raciocínio aberto da NVIDIA, baseado num híbrido Mamba-Transformer para saídas longas mais rápidas
description: O pequeno modelo de raciocínio aberto da NVIDIA, baseado num híbrido Mamba-Transformer para saídas longas mais rápidas
company: nvidia
model_type: Reasoning
logo_url: ''
product_url: https://research.nvidia.com/labs/adlr/NVIDIA-Nemotron-Nano-2/
price: Free
rank: 5
release_date: '2025-08-18'
param_count: 9B and 12B
context_window_tokens: 128000
modality:
- text
open_weight: true
license: NVIDIA Open Model License
api_available: true
access_methods:
- API
- Self-hosted
runs_at_home: true
platforms:
- Hugging Face
- NVIDIA NIM
date: '2026-12-31'
tags:
- llm
- open-weight
- reasoning
- mamba
- efficient
extra_model_types:
- Language
i18n_source: 'df596656561b'
---

O Nemotron Nano 2 é uma família de modelos de raciocínio pequenos da NVIDIA, com um modelo de chat de 9 bilhões de parâmetros destilado de uma base de 12 bilhões. Ele troca a maioria das camadas de autoatenção por camadas Mamba-2, o que mantém a geração rápida quando o modelo escreve longas cadeias de raciocínio: a NVIDIA informa até seis vezes a vazão do Qwen3-8B em cargas de raciocínio, com precisão igual ou maior. Lida com contexto de 128K tokens em uma única GPU, permite limitar o orçamento de raciocínio em tempo de execução e é distribuído com boa parte dos dados de pré-treinamento sob a NVIDIA Open Model License.
