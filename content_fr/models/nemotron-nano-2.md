---
title: Nemotron Nano 2
name: Nemotron Nano 2
slug: nemotron-nano-2
subtitle: Le petit modèle de raisonnement ouvert de NVIDIA, bâti sur un hybride Mamba-Transformer pour des sorties longues plus rapides
description: Le petit modèle de raisonnement ouvert de NVIDIA, bâti sur un hybride Mamba-Transformer pour des sorties longues plus rapides
company: nvidia
model_type: Reasoning
logo_url: ''
product_url: https://research.nvidia.com/labs/adlr/NVIDIA-Nemotron-Nano-2/
price: Free
rank: 5
release_date: '2025-08-18'
param_count: 9B and 12B
context_window_tokens: 128000
modality:
- text
open_weight: true
license: NVIDIA Open Model License
api_available: true
access_methods:
- API
- Self-hosted
runs_at_home: true
platforms:
- Hugging Face
- NVIDIA NIM
date: '2026-12-31'
tags:
- llm
- open-weight
- reasoning
- mamba
- efficient
extra_model_types:
- Language
i18n_source: 'df596656561b'
---

Nemotron Nano 2 est une famille de petits modèles de raisonnement de NVIDIA, avec un modèle de chat de 9 milliards de paramètres distillé à partir d'une base de 12 milliards. Il remplace la plupart des couches d'auto-attention par des couches Mamba-2, ce qui garde la génération rapide quand le modèle écrit de longues chaînes de raisonnement : NVIDIA annonce jusqu'à six fois le débit de Qwen3-8B sur des charges de raisonnement, avec une précision égale ou supérieure. Il gère un contexte de 128K tokens sur un seul GPU, permet de plafonner le budget de réflexion à l'exécution et est livré avec une bonne partie de ses données de pré-entraînement sous la NVIDIA Open Model License.
