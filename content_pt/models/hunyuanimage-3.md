---
title: HunyuanImage 3.0
name: HunyuanImage 3.0
slug: hunyuanimage-3
subtitle: O modelo de imagem aberto de 80B da Tencent, um MoE multimodal nativo entre os maiores geradores de imagem abertos
description: O modelo de imagem aberto de 80B da Tencent, um MoE multimodal nativo entre os maiores geradores de imagem abertos
company: tencent
model_type: Image Generation
logo_url: ''
product_url: https://github.com/Tencent-Hunyuan/HunyuanImage-3.0
price: Free
rank: 6
release_date: '2025-09-28'
param_count: 80B (13B active)
modality:
- text
- image
open_weight: true
license: Tencent Hunyuan Community License
api_available: true
access_methods:
- API
- Self-hosted
runs_at_home: false
platforms:
- Hugging Face
- GitHub
- Tencent Cloud
date: '2026-12-31'
tags:
- image-generation
- open-weight
- mixture-of-experts
- multimodal
- tencent
extra_model_types:
- Multimodal
i18n_source: '47cc1a36e544'
---

O HunyuanImage 3.0 é o modelo de geração de imagens de código aberto da Tencent, lançado no fim de setembro de 2025. Em vez do transformador de difusão usual, é um modelo autorregressivo multimodal nativo: uma única rede de mistura de especialistas com 80 bilhões de parâmetros, cerca de 13 bilhões ativos por token, que cuida tanto da compreensão da linguagem quanto da criação da imagem. A Tencent o apresenta como o maior modelo de imagem aberto no lançamento, com boa fidelidade ao prompt, raciocínio baseado em conhecimento sobre o que desenhar e bom texto dentro das imagens. Os pesos e o código são públicos sob a Tencent Hunyuan Community License, e executá-lo exige várias GPUs com bastante memória.
