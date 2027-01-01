---
title: Wan 2.2
name: Wan 2.2
slug: wan-2-2
subtitle: O modelo de vídeo aberto da Alibaba e o primeiro de vídeo com mistura de especialistas, com uma versão de 5B que roda numa RTX 4090
description: O modelo de vídeo aberto da Alibaba e o primeiro de vídeo com mistura de especialistas, com uma versão de 5B que roda numa RTX 4090
company: alibaba
model_type: Video Generation
logo_url: ''
product_url: https://github.com/Wan-Video/Wan2.2
price: Free
rank: 7
release_date: '2025-07-28'
param_count: 27B (14B active)
modality:
- text
- image
- video
open_weight: true
license: Apache 2.0
api_available: true
access_methods:
- API
- Self-hosted
runs_at_home: true
platforms:
- Hugging Face
- ModelScope
- ComfyUI
- Alibaba Cloud
date: '2026-12-31'
tags:
- video-generation
- open-weight
- mixture-of-experts
- text-to-video
- image-to-video
i18n_source: '76e960b41cae'
---

O Wan 2.2 é o lançamento de geração de vídeo de código aberto da Alibaba de julho de 2025, sob Apache 2.0, e o primeiro modelo de vídeo aberto com arquitetura de mistura de especialistas. Ele usa dois especialistas, um para as etapas iniciais ruidosas da remoção de ruído e outro para as etapas posteriores de detalhe, e por isso tem 27 bilhões de parâmetros no total, com apenas 14 bilhões ativos por vez. O lançamento tem modelos A14B de texto para vídeo e de imagem para vídeo e um modelo híbrido de 5 bilhões de parâmetros que faz clipes em 720p em uma única RTX 4090. Os pesos estão no Hugging Face e no ModelScope, e o ComfyUI o suporta diretamente.
