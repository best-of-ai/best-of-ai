---
title: Qwen3-Next
name: Qwen3-Next
slug: qwen3-next
subtitle: 1トークンあたり約30億パラメータだけを使う、Alibabaの800億パラメータのオープンモデル
description: 1トークンあたり約30億パラメータだけを使う、Alibabaの800億パラメータのオープンモデル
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

Qwen3-Nextは、線形アテンションと通常のアテンション、非常にスパースなMixture of Expertsの層を組み合わせたAlibabaの実験的なアーキテクチャです。公開モデルは総パラメータ数が800億で、トークンごとに約30億が動きます。Instruct版とThinking版があり、ライセンスはApache 2.0です。Alibabaによると、学習コストはQwen3-32Bのごく一部で、長い入力では数倍速く動作し、ネイティブのコンテキスト長は262,144トークンです。のちのQwenシリーズで使われる設計の先行版という位置づけです。
