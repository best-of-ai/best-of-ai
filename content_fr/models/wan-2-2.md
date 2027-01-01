---
title: Wan 2.2
name: Wan 2.2
slug: wan-2-2
subtitle: Le modèle vidéo ouvert d'Alibaba, premier modèle vidéo en mélange d'experts, avec une version 5B qui tourne sur une RTX 4090
description: Le modèle vidéo ouvert d'Alibaba, premier modèle vidéo en mélange d'experts, avec une version 5B qui tourne sur une RTX 4090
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

Wan 2.2 est la version de génération vidéo open source d'Alibaba de juillet 2025, sous Apache 2.0, et le premier modèle vidéo ouvert bâti sur un mélange d'experts. Il utilise deux experts, l'un pour les premières étapes bruitées du débruitage et l'autre pour les étapes de détail suivantes : il compte ainsi 27 milliards de paramètres au total, dont 14 milliards seulement actifs à la fois. La version comprend des modèles A14B texte-vers-vidéo et image-vers-vidéo, ainsi qu'un modèle hybride de 5 milliards de paramètres qui produit des clips en 720p sur une seule RTX 4090. Les poids sont sur Hugging Face et ModelScope, et ComfyUI le prend en charge directement.
