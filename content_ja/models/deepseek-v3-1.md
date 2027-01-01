---
title: DeepSeek-V3.1
name: DeepSeek-V3.1
slug: deepseek-v3-1
subtitle: 同じ重みで思考モードと非思考モードを切り替えられる、DeepSeekのハイブリッドモデル
description: 同じ重みで思考モードと非思考モードを切り替えられる、DeepSeekのハイブリッドモデル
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

DeepSeek-V3.1は、かつて別々の製品だったチャットモデルのV3と推論モデルのR1を、総パラメータ数6,710億、アクティブ370億の1つのMixture of Expertsモデルにまとめたものです。思考モードと非思考モードをスイッチで切り替えます。APIではdeepseek-chatが高速モード、deepseek-reasonerが思考モードに対応し、アプリではDeepThinkボタンとして表示されます。DeepSeekによれば、思考モードはR1-0528より速く答え、ツール利用やエージェントのタスクにも強くなっています。コンテキスト長は128Kトークン、重みはMITライセンスで、2025年9月以降のAPI価格は入力100万トークンあたり約0.56ドル、出力あたり約1.68ドルです。
