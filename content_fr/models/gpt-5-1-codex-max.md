---
title: GPT-5.1-Codex-Max
name: GPT-5.1-Codex-Max
slug: gpt-5-1-codex-max
subtitle: Le modèle Codex d'OpenAI entraîné pour continuer à travailler sur plusieurs fenêtres de contexte lors de longues tâches de code
description: Le modèle Codex d'OpenAI entraîné pour continuer à travailler sur plusieurs fenêtres de contexte lors de longues tâches de code
company: openai
model_type: Code
logo_url: ''
product_url: https://openai.com/index/gpt-5-1-codex-max/
price: Paid
rank: 6
release_date: '2025-11-19'
param_count: Undisclosed
context_window_tokens: 400000
modality:
- text
- code
open_weight: false
license: Proprietary
input_price_usd_per_m: 1.25
output_price_usd_per_m: 10
api_available: true
access_methods:
- API
- Chat UI
runs_at_home: false
platforms:
- Codex
- OpenAI API
date: '2026-12-31'
tags:
- coding
- agentic
- long-running
- api
- codex
i18n_source: '7ee2eb42055b'
---

GPT-5.1-Codex-Max est la version de GPT-5.1 qu'OpenAI a conçue pour les longues sessions de code agentique dans Codex. Son ajout principal est la compaction : quand une tâche remplit la fenêtre de contexte, le modèle élague son propre historique et poursuit, si bien qu'un même travail peut s'étendre sur des millions de tokens et de nombreuses heures. Il a été lancé le 19 novembre 2025 dans le CLI Codex, l'extension d'IDE, le cloud et la revue de code, puis est arrivé dans la Responses API à 1,25 $ par million de tokens en entrée et 10 $ par million en sortie, avec une fenêtre de contexte de 400 000 tokens. La documentation de l'API d'OpenAI le signale désormais comme arrêté au profit de modèles Codex plus récents.
