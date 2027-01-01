---
title: Qwen3-Next
name: Qwen3-Next
slug: qwen3-next
subtitle: Alibabas offenes 80B-Modell, das pro Token nur rund 3B Parameter aktiviert
description: Alibabas offenes 80B-Modell, das pro Token nur rund 3B Parameter aktiviert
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

Qwen3-Next ist eine experimentelle Architektur von Alibaba, die lineare Attention mit Standard-Attention und einer sehr dünn besetzten Mixture-of-Experts-Schicht verbindet. Das offene Modell hat insgesamt 80 Milliarden Parameter und aktiviert pro Token etwa 3 Milliarden. Es gibt Instruct- und Thinking-Versionen unter der Apache-2.0-Lizenz. Laut Alibaba kostete das Training nur einen kleinen Bruchteil von Qwen3-32B, und bei langen Eingaben läuft es um ein Mehrfaches schneller, mit einem nativen Kontext von 262.144 Tokens. Es diente als Vorschau auf das Design späterer Qwen-Generationen.
