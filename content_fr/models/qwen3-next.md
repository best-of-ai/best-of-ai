---
title: Qwen3-Next
name: Qwen3-Next
slug: qwen3-next
subtitle: Le modèle ouvert de 80 Md de paramètres d'Alibaba, qui n'en active qu'environ 3 Md par token
description: Le modèle ouvert de 80 Md de paramètres d'Alibaba, qui n'en active qu'environ 3 Md par token
company: alibaba
model_type: Language
logo_url: ''
product_url: https://qwen.ai/
price: Free
rank: 6
release_date: '2025-09-10'
param_count: 80B (3B active)
context_window_tokens: 262144
modality:
- text
open_weight: true
license: Apache 2.0
api_available: true
access_methods:
- API
- Self-hosted
runs_at_home: true
platforms:
- Hugging Face
- Alibaba Cloud
- ModelScope
date: '2026-12-31'
tags:
- llm
- open-weight
- mixture-of-experts
- efficient
- long-context
extra_model_types:
- Reasoning
i18n_source: 'a51cb552e0b1'
---

Qwen3-Next est une architecture expérimentale d'Alibaba qui associe attention linéaire, attention classique et une couche de mélange d'experts très parcimonieuse. La version ouverte compte 80 milliards de paramètres au total et en active environ 3 milliards par token. Elle existe en versions Instruct et Thinking sous licence Apache 2.0. Alibaba affirme l'avoir entraînée pour une petite fraction du coût de Qwen3-32B et qu'elle tourne plusieurs fois plus vite sur les longues entrées, avec un contexte natif de 262 144 tokens. Elle a servi d'aperçu de l'architecture reprise dans les générations suivantes de Qwen.
