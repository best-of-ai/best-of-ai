---
title: HunyuanImage 3.0
name: HunyuanImage 3.0
slug: hunyuanimage-3
subtitle: Le modèle d'images ouvert de 80 Md de paramètres de Tencent, un MoE multimodal natif parmi les plus grands générateurs d'images ouverts
description: Le modèle d'images ouvert de 80 Md de paramètres de Tencent, un MoE multimodal natif parmi les plus grands générateurs d'images ouverts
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

HunyuanImage 3.0 est le modèle de génération d'images open source de Tencent, sorti fin septembre 2025. Au lieu du transformeur de diffusion habituel, c'est un modèle autorégressif multimodal natif : un seul réseau en mélange d'experts de 80 milliards de paramètres, dont environ 13 milliards actifs par token, qui assure à la fois la compréhension du langage et la création de l'image. Tencent le présente comme le plus grand modèle d'images ouvert à sa sortie, avec un bon respect du prompt, un raisonnement fondé sur les connaissances pour décider quoi dessiner et un bon rendu du texte. Les poids et le code sont publics sous la Tencent Hunyuan Community License, et l'exécuter demande plusieurs GPU à grande mémoire.
