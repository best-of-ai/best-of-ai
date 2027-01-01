---
title: DINOv3
name: DINOv3
slug: dinov3
subtitle: Le backbone de vision auto-supervisé de Meta, porté à 7 Md de paramètres et 1,7 milliard d'images non étiquetées
description: Le backbone de vision auto-supervisé de Meta, porté à 7 Md de paramètres et 1,7 milliard d'images non étiquetées
company: meta-ai
model_type: Multimodal
logo_url: ''
product_url: https://ai.meta.com/dinov3/
price: Free
rank: 6
release_date: '2025-08-14'
param_count: 7B
modality:
- image
open_weight: true
license: DINOv3 License
api_available: false
access_methods:
- Self-hosted
runs_at_home: true
platforms:
- Hugging Face
- GitHub
date: '2026-12-31'
tags:
- computer-vision
- self-supervised
- open-weight
- backbone
- meta
i18n_source: '310818bd033a'
---

DINOv3 est le modèle de vision auto-supervisé de troisième génération de Meta, publié le 14 août 2025. Un enseignant de 7 milliards de paramètres a été entraîné sur environ 1,7 milliard d'images sans étiquettes humaines, puis distillé en une famille de modèles plus petits, ViT comme ConvNeXt, pour que l'on puisse choisir une taille adaptée à son matériel. Ses caractéristiques fonctionnent bien pour les tâches denses comme la segmentation, l'estimation de profondeur et la détection d'objets, même avec un backbone gelé, et Meta le montre égalant ou dépassant des systèmes spécialisés dans plusieurs domaines. Il est publié sous une licence propre, DINOv3, qui autorise l'usage commercial.
