---
title: DeepSeek-V3.1
name: DeepSeek-V3.1
slug: deepseek-v3-1
subtitle: DeepSeeks Hybridmodell, das mit denselben Gewichten im Denk- und im Direktmodus läuft
description: DeepSeeks Hybridmodell, das mit denselben Gewichten im Denk- und im Direktmodus läuft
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

DeepSeek-V3.1 fasst in einem einzigen Mixture-of-Experts-Modell mit 671 Milliarden Parametern, davon 37 Milliarden aktiv, zusammen, was vorher zwei Produkte waren: das Chat-Modell V3 und das Reasoning-Modell R1. Ein Schalter wählt zwischen Denk- und Direktmodus: In der API ist deepseek-chat der schnelle Modus und deepseek-reasoner der Denkmodus, in der App erscheint er als DeepThink-Schaltfläche. Laut DeepSeek antwortet der Denkmodus schneller als R1-0528 und kommt besser mit Tool-Nutzung und Agentenaufgaben zurecht. Das Kontextfenster umfasst 128K Tokens, die Gewichte stehen unter der MIT-Lizenz, und der API-Preis seit September 2025 liegt bei rund 0,56 $ pro Million Eingabe-Tokens und 1,68 $ pro Million Ausgabe-Tokens.
