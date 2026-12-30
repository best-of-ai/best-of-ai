---
title: 'Hy4.1 Flash'
name: 'Hy4.1 Flash'
slug: 'hy4-1-flash'
subtitle: 'Le modèle multimodal MoE à poids ouverts de Tencent, 220B de paramètres dont 12B actifs et 1M de tokens de contexte'
description: 'Le modèle multimodal MoE à poids ouverts de Tencent, 220B de paramètres dont 12B actifs et 1M de tokens de contexte'
company: 'tencent'
model_type: 'Multimodal'
logo_url: ''
product_url: 'https://huggingface.co/tencent/Hy4.1-flash'
price: 'Free'
rank: 6
release_date: '2026-12-24'
param_count: '220B (MoE, 12B active)'
context_window_tokens: 1048576
modality: [text, image]
open_weight: true
license: 'Tencent Hy License'
api_available: false
access_methods: [Self-hosted]
runs_at_home: false
platforms: ['Hugging Face', 'ModelScope', 'Tencent Yuanbao', 'WorkBuddy']
date: '2026-12-26'
tags: [llm, multimodal, open-weights, moe, computer-use]
extra_model_types: ['Code']
i18n_source: '1bcff19f9a55'
---

Tencent a publié Hy4.1 Flash en poids ouverts le 24 décembre 2026, avec une version INT4. Il compte 220 milliards de paramètres au total, dont 64 milliards de paramètres Engram, et 12 milliards actifs par token. Il accepte le texte et les images, produit du texte et offre une fenêtre de contexte de 1 048 576 tokens. Tencent indique qu'il obtient 74,9 % à OSWorld 2.1 pour l'utilisation de l'ordinateur, soit 6,8 points de plus que Hy4 Flash, et qu'il fait mieux que Hy4 en front-end, SVG et design visuel. Les poids sont sur Hugging Face, ModelScope et AtomGit sous la licence Tencent Hy License, et le modèle est disponible dans WorkBuddy, de Tencent.
