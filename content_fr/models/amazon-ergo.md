---
title: 'Amazon Ergo'
name: 'Amazon Ergo'
slug: 'amazon-ergo'
subtitle: 'Le premier modèle à poids ouverts d''Amazon, un MoE de 1,1 billion de paramètres conçu pour l''ingénierie logicielle et les agents de longue durée'
description: 'Le premier modèle à poids ouverts d''Amazon, un MoE de 1,1 billion de paramètres conçu pour l''ingénierie logicielle et les agents de longue durée'
company: 'amazon'
model_type: 'Code'
logo_url: ''
product_url: 'https://aws.amazon.com/products/ergo/'
price: 'Free'
rank: 7
release_date: '2026-12-01'
param_count: '1.1T (MoE, 55B active)'
context_window_tokens: 1000000
modality: [text]
open_weight: true
license: 'Amazon Ergo Open-Weights License'
input_price_usd_per_m: 1
output_price_usd_per_m: 3
api_available: true
access_methods: [Self-hosted, API]
runs_at_home: false
platforms: ['Amazon Bedrock', 'Hugging Face']
date: '2026-12-17'
tags: [llm, coding, agentic, open-weights, moe]
extra_model_types: ['Reasoning']
i18n_source: 'e8866a0a9fc4'
---

Amazon a lancé Ergo le 1er décembre 2026 lors d'AWS re:Invent, un modèle de raisonnement à poids ouverts pour l'ingénierie logicielle et le travail d'agents au long cours. C'est un modèle à mélange d'experts de 1,1 billion de paramètres, dont 55 milliards actifs par token, avec une fenêtre de contexte de 1 million de tokens et jusqu'à 128 000 tokens en sortie. Les poids sont téléchargeables gratuitement sous la licence Amazon Ergo Open-Weights, qui autorise l'usage commercial mais n'est pas une licence open source au sens de l'OSI. Sur Amazon Bedrock, il coûte 1 dollar par million de tokens en entrée et 3 dollars en sortie, et AWS indique environ 400 tokens de sortie par seconde. Les benchmarks d'Amazon le placent premier parmi les modèles à poids ouverts américains sur ses tests de code, tandis que Kimi K3.1 Pro obtient de meilleurs scores sur certains tests publics.
