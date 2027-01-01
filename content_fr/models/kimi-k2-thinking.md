---
title: Kimi K2 Thinking
name: Kimi K2 Thinking
slug: kimi-k2-thinking
subtitle: Le modèle de raisonnement ouvert de Moonshot, à mille milliards de paramètres, qui enchaîne des centaines d'appels d'outils
description: Le modèle de raisonnement ouvert de Moonshot, à mille milliards de paramètres, qui enchaîne des centaines d'appels d'outils
company: moonshot-ai
model_type: Reasoning
logo_url: ''
product_url: https://moonshotai.github.io/Kimi-K2/thinking.html
price: Free
rank: 7
release_date: '2025-11-06'
param_count: 1T (32B active)
context_window_tokens: 256000
modality:
- text
open_weight: true
license: Modified MIT
input_price_usd_per_m: 0.6
output_price_usd_per_m: 2.5
api_available: true
access_methods:
- API
- Self-hosted
- Chat UI
runs_at_home: false
platforms:
- Hugging Face
- Kimi API
- OpenRouter
- NVIDIA NIM
date: '2026-12-31'
tags:
- llm
- open-weight
- reasoning
- agentic
- mixture-of-experts
extra_model_types:
- Code
i18n_source: '3dba5a54892f'
---

Kimi K2 Thinking est la version raisonnement de Kimi K2. Il garde l'architecture en mélange d'experts à mille milliards de paramètres dont 32 milliards actifs et une fenêtre de contexte de 256K tokens, et y ajoute de longues chaînes de réflexion entrecoupées d'utilisation d'outils. Moonshot affirme qu'il peut enchaîner 200 à 300 appels d'outils sans intervention humaine, ce qui explique ses bons résultats sur les benchmarks de recherche et de code agentiques à sa sortie. Les poids utilisent une précision INT4 native issue d'un entraînement tenant compte de la quantification, ce qui a ramené le téléchargement à environ 594 Go et doublé la vitesse de génération. Ils sont publiés sous une licence MIT modifiée, et les hébergeurs tiers facturent environ 0,60 $ par million de tokens en entrée et 2,50 $ par million en sortie.
