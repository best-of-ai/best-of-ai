---
title: DeepSeek-OCR
name: DeepSeek-OCR
slug: deepseek-ocr
subtitle: O modelo aberto de 3B da DeepSeek que lê documentos comprimindo páginas em poucos tokens visuais
description: O modelo aberto de 3B da DeepSeek que lê documentos comprimindo páginas em poucos tokens visuais
company: deepseek
model_type: Multimodal
logo_url: ''
product_url: https://github.com/deepseek-ai/DeepSeek-OCR
price: Free
rank: 5
release_date: '2025-10-20'
param_count: 3B
modality:
- text
- image
open_weight: true
license: MIT
api_available: false
access_methods:
- Self-hosted
runs_at_home: true
platforms:
- Hugging Face
- GitHub
date: '2026-12-31'
tags:
- ocr
- document-understanding
- open-weight
- vision
- compression
i18n_source: 'd8eaa14c9adf'
---

O DeepSeek-OCR é um modelo pequeno que converte imagens de páginas em texto e markdown estruturado. A ideia central é a compressão óptica: um codificador de visão condensa uma página em bem menos tokens do que o texto que ela contém, e um decodificador de mistura de especialistas com 3 bilhões de parâmetros lê o texto de volta. A DeepSeek relata cerca de 97% de precisão de decodificação com compressão de aproximadamente dez vezes, o que aponta para um jeito mais barato de entregar documentos longos aos modelos de linguagem. O código e os pesos estão no GitHub e no Hugging Face sob licença MIT e rodam em uma única GPU.
