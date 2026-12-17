---
title: 'Amazon Ergo'
name: 'Amazon Ergo'
slug: 'amazon-ergo'
subtitle: 'Amazons erstes Open-Weight-Modell, ein MoE mit 1,1 Billionen Parametern für Softwareentwicklung und lang laufende Agenten'
description: 'Amazons erstes Open-Weight-Modell, ein MoE mit 1,1 Billionen Parametern für Softwareentwicklung und lang laufende Agenten'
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

Amazon hat Ergo am 1. Dezember 2026 auf der AWS re:Invent als Open-Weight-Reasoning-Modell für Softwareentwicklung und lang laufende Agentenarbeit veröffentlicht. Es ist ein Mixture-of-Experts-Modell mit 1,1 Billionen Parametern, davon 55 Milliarden aktiv pro Token, und einem Kontextfenster von 1 Million Tokens bei bis zu 128.000 Ausgabe-Tokens. Die Gewichte lassen sich unter der Amazon Ergo Open-Weights License kostenlos herunterladen; sie erlaubt kommerzielle Nutzung, ist aber keine Open-Source-Lizenz im Sinne der OSI. Auf Amazon Bedrock kostet es 1 Dollar pro Million Eingabe-Tokens und 3 Dollar pro Million Ausgabe-Tokens, und AWS nennt rund 400 Ausgabe-Tokens pro Sekunde. In Amazons eigenen Benchmarks liegt es bei den Coding-Tests vor den anderen US-amerikanischen Open-Weight-Modellen, während Kimi K3.1 Pro in einigen öffentlichen Tests besser abschneidet.
