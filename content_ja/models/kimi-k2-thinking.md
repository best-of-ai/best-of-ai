---
title: Kimi K2 Thinking
name: Kimi K2 Thinking
slug: kimi-k2-thinking
subtitle: 数百回のツール呼び出しを連続でこなす、Moonshotの1兆パラメータのオープン推論モデル
description: 数百回のツール呼び出しを連続でこなす、Moonshotの1兆パラメータのオープン推論モデル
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

Kimi K2 Thinkingは、Kimi K2の推論版です。総パラメータ数1兆でアクティブ320億のMixture of Expertsという設計と、256Kトークンのコンテキスト長を引き継ぎ、ツール利用をはさみながら長く考え続ける仕組みを加えています。Moonshotによると、人手の指示なしにツール呼び出しを200〜300回続けて実行でき、公開時のエージェント型の検索・コーディングのベンチマークで好成績でした。重みは量子化を考慮した学習によるネイティブINT4で、ダウンロードは約594GBに縮み、生成速度は約2倍になりました。ライセンスは修正版MITで、外部のホスティング事業者の価格は入力100万トークンあたり約0.60ドル、出力あたり約2.50ドルです。
