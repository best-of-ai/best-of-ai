---
title: DeepSeek-V3.1
name: DeepSeek-V3.1
slug: deepseek-v3-1
subtitle: Le modèle hybride de DeepSeek, qui fonctionne en mode réflexion et en mode direct avec les mêmes poids
description: Le modèle hybride de DeepSeek, qui fonctionne en mode réflexion et en mode direct avec les mêmes poids
company: deepseek
model_type: Language
logo_url: ''
product_url: https://api-docs.deepseek.com/news/news250821
price: Free
rank: 7
release_date: '2025-08-21'
param_count: 671B (37B active)
context_window_tokens: 128000
modality:
- text
open_weight: true
license: MIT
input_price_usd_per_m: 0.56
output_price_usd_per_m: 1.68
api_available: true
access_methods:
- API
- Self-hosted
- Chat UI
runs_at_home: false
platforms:
- Hugging Face
- DeepSeek API
- OpenRouter
date: '2026-12-31'
tags:
- llm
- open-weight
- reasoning
- hybrid-thinking
- mixture-of-experts
extra_model_types:
- Reasoning
i18n_source: 'f2258d9ec53b'
---

DeepSeek-V3.1 réunit dans un seul modèle en mélange d'experts de 671 milliards de paramètres dont 37 milliards actifs ce qui faisait deux produits : le modèle de chat V3 et le modèle de raisonnement R1. Un interrupteur choisit entre mode réflexion et mode direct : dans l'API, deepseek-chat est le mode rapide et deepseek-reasoner le mode réflexion, et l'application l'expose sous la forme d'un bouton DeepThink. DeepSeek affirme que le mode réflexion répond plus vite que R1-0528 et gère mieux l'usage d'outils et les tâches d'agent. La fenêtre de contexte est de 128K tokens, les poids sont sous licence MIT et le tarif de l'API depuis septembre 2025 est d'environ 0,56 $ par million de tokens en entrée et 1,68 $ par million en sortie.
