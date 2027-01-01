---
title: Kimi K2 Thinking
name: Kimi K2 Thinking
slug: kimi-k2-thinking
subtitle: Moonshots offenes Reasoning-Modell mit einer Billion Parametern, das Hunderte Tool-Aufrufe verkettet
description: Moonshots offenes Reasoning-Modell mit einer Billion Parametern, das Hunderte Tool-Aufrufe verkettet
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

Kimi K2 Thinking ist die Reasoning-Version von Kimi K2. Es behält das Mixture-of-Experts-Design mit einer Billion Parametern, davon 32 Milliarden aktiv, und das Kontextfenster von 256K Tokens und ergänzt lange Denkketten, die mit Tool-Nutzung verzahnt sind. Moonshot sagt, es könne 200 bis 300 Tool-Aufrufe hintereinander ohne menschliche Steuerung ausführen, weshalb es zum Start bei agentischen Such- und Programmier-Benchmarks gut abschnitt. Die Gewichte nutzen native INT4-Präzision aus quantisierungsbewusstem Training, wodurch der Download auf rund 594 GB schrumpfte und die Generierung doppelt so schnell lief. Sie stehen unter einer modifizierten MIT-Lizenz, und externe Anbieter verlangen etwa 0,60 $ pro Million Eingabe-Tokens und 2,50 $ pro Million Ausgabe-Tokens.
