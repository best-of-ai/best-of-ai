---
title: 'Muse Glimmer 1.5'
name: 'Muse Glimmer 1.5'
slug: 'muse-glimmer-1-5'
subtitle: 'Le modèle multimodal dense de 30B à poids ouverts de Meta pour le travail agentique et le code en local, désormais avec l''entrée vidéo'
description: 'Le modèle multimodal dense de 30B à poids ouverts de Meta pour le travail agentique et le code en local, désormais avec l''entrée vidéo'
company: 'meta-ai'
model_type: 'Multimodal'
logo_url: ''
product_url: 'https://research.meta.ai/blog/muse-glimmer-1-5'
price: 'Free'
rank: 7
release_date: '2026-12-18'
param_count: '30B'
context_window_tokens: 1048576
modality: [text, image, video]
open_weight: true
license: 'Apache-2.0'
api_available: false
access_methods: [Self-hosted]
runs_at_home: true
platforms: ['Hugging Face', 'dev.meta.ai']
date: '2026-12-26'
tags: [llm, multimodal, open-weights, agentic, on-device, apache-2.0]
extra_model_types: ['Code']
i18n_source: 'd6826b56ba7f'
---

Meta a publié Muse Glimmer 1.5 le 18 décembre 2026 sous licence Apache 2.0. C'est un modèle dense de 30 milliards de paramètres qui accepte les images et la vidéo et tourne sur un Mac ou un PC avec un seul GPU grand public. Meta indique qu'il progresse nettement par rapport à Muse Glimmer 1.0 en travail agentique et en code, avec moins d'appels d'outils et des raisonnements plus courts, et qu'il garde l'effort de raisonnement de low à xhigh. Les versions INT4 et NVFP4 tiennent avec un contexte de 1 million de tokens dans environ 22 Gio de mémoire. Les poids, les variantes quantifiées et les drafters DFlash-2 sont sur Hugging Face et dev.meta.ai, et Meta a aussi publié le paquet open source muse-inference.
