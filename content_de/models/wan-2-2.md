---
title: Wan 2.2
name: Wan 2.2
slug: wan-2-2
subtitle: Alibabas offenes Videomodell und das erste Video-MoE, mit einer 5B-Version für eine einzelne RTX 4090
description: Alibabas offenes Videomodell und das erste Video-MoE, mit einer 5B-Version für eine einzelne RTX 4090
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

Wan 2.2 ist Alibabas Open-Source-Videogenerierung vom Juli 2025 unter Apache 2.0 und das erste offene Videomodell mit Mixture-of-Experts-Architektur. Es nutzt zwei Experten, einen für die verrauschten frühen Entrauschungsschritte und einen für die späteren Detailschritte, und hat so insgesamt 27 Milliarden Parameter, von denen nur 14 Milliarden gleichzeitig aktiv sind. Die Veröffentlichung umfasst A14B-Modelle für Text-zu-Video und Bild-zu-Video sowie ein hybrides Modell mit 5 Milliarden Parametern, das 720p-Clips auf einer einzelnen RTX 4090 erzeugt. Die Gewichte liegen auf Hugging Face und ModelScope, und ComfyUI unterstützt es direkt.
