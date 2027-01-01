---
title: MiniMax M2
name: MiniMax M2
slug: minimax-m2
subtitle: Le modèle ouvert de 230 Md de paramètres de MiniMax, qui n'en active que 10 Md, au prix pensé pour les agents et le code
description: Le modèle ouvert de 230 Md de paramètres de MiniMax, qui n'en active que 10 Md, au prix pensé pour les agents et le code
company: minimax-ai
model_type: Language
logo_url: ''
product_url: https://www.minimax.io/news/minimax-m2
price: Free
rank: 7
release_date: '2025-10-27'
param_count: 230B (10B active)
modality:
- text
open_weight: true
license: MIT
input_price_usd_per_m: 0.3
output_price_usd_per_m: 1.2
api_available: true
access_methods:
- API
- Self-hosted
- Chat UI
runs_at_home: false
platforms:
- Hugging Face
- MiniMax API
- OpenRouter
- NVIDIA NIM
date: '2026-12-31'
tags:
- llm
- open-weight
- coding
- agentic
- mixture-of-experts
extra_model_types:
- Code
i18n_source: '9710ddf8ba66'
---

MiniMax M2 est un modèle en mélange d'experts parcimonieux, avec 230 milliards de paramètres au total et seulement environ 10 milliards actifs par token. Cette petite taille active le rend rapide et peu coûteux à servir, et MiniMax facture son API 0,30 $ par million de tokens en entrée et 1,20 $ par million en sortie. Il a été conçu pour le code et les flux d'agents, y compris les longues chaînes d'appels d'outils et la réflexion entre les étapes. Les poids sont sur Hugging Face sous une licence de type MIT, et les versions suivantes, comme M2.1 et M2.5, s'appuient sur lui.
