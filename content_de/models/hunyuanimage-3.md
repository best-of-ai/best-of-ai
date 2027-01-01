---
title: HunyuanImage 3.0
name: HunyuanImage 3.0
slug: hunyuanimage-3
subtitle: Tencents offenes 80B-Bildmodell, ein nativ multimodales MoE und einer der größten offenen Bildgeneratoren
description: Tencents offenes 80B-Bildmodell, ein nativ multimodales MoE und einer der größten offenen Bildgeneratoren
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

HunyuanImage 3.0 ist Tencents Open-Source-Modell zur Bilderzeugung, veröffentlicht Ende September 2025. Statt des üblichen Diffusion-Transformers ist es ein nativ multimodales autoregressives Modell: ein einziges Mixture-of-Experts-Netz mit 80 Milliarden Parametern, davon etwa 13 Milliarden aktiv pro Token, das sowohl das Sprachverständnis als auch die Bilderzeugung übernimmt. Tencent stellt es als größtes offenes Bildmodell zum Erscheinungszeitpunkt dar, mit starker Prompt-Treue, wissensbasiertem Schlussfolgern darüber, was gezeichnet werden soll, und gutem Text im Bild. Gewichte und Code sind unter der Tencent Hunyuan Community License öffentlich, und der Betrieb braucht mehrere GPUs mit viel Speicher.
