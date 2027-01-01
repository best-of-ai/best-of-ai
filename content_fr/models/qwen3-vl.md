---
title: Qwen3-VL
name: Qwen3-VL
slug: qwen3-vl
subtitle: Le modèle ouvert vision-langage d'Alibaba pour les images, la vidéo et les agents qui pilotent des écrans
description: Le modèle ouvert vision-langage d'Alibaba pour les images, la vidéo et les agents qui pilotent des écrans
company: alibaba
model_type: Multimodal
logo_url: ''
product_url: https://qwen.ai/
price: Free
rank: 6
release_date: '2025-09-23'
param_count: 235B (22B active)
context_window_tokens: 262144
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
runs_at_home: false
platforms:
- Hugging Face
- Alibaba Cloud
- ModelScope
date: '2026-12-31'
tags:
- vision-language
- open-weight
- multimodal
- video-understanding
- agentic
extra_model_types:
- Reasoning
i18n_source: 'e021132fb1a1'
---

Qwen3-VL est la branche vision-langage de la famille Qwen3 d'Alibaba. Le modèle ouvert phare compte 235 milliards de paramètres dont 22 milliards actifs, et des tailles plus petites, denses ou en mélange d'experts, existent pour du matériel plus léger, toutes sous Apache 2.0 avec des versions Instruct et Thinking. Il lit des images, de longs documents et de la vidéo, localise des objets et peut piloter des interfaces de téléphone et de bureau comme agent visuel. La fenêtre de contexte native est de 256K tokens et peut être étendue jusqu'à environ un million, de quoi traiter de longues vidéos et de gros ensembles de documents.
