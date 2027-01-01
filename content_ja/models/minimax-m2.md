---
title: MiniMax M2
name: MiniMax M2
slug: minimax-m2
subtitle: アクティブは100億パラメータだけで、エージェントとコーディング向けの価格設定を持つMiniMaxの2,300億パラメータのオープンモデル
description: アクティブは100億パラメータだけで、エージェントとコーディング向けの価格設定を持つMiniMaxの2,300億パラメータのオープンモデル
company: minimax-ai
model_type: Language
logo_url: ''
product_url: https://www.minimax.io/news/minimax-m2
price: Free
rank: 7
release_date: '2025-10-27'
param_count: 230B (10B active)
modality:
- text
open_weight: true
license: MIT
input_price_usd_per_m: 0.3
output_price_usd_per_m: 1.2
api_available: true
access_methods:
- API
- Self-hosted
- Chat UI
runs_at_home: false
platforms:
- Hugging Face
- MiniMax API
- OpenRouter
- NVIDIA NIM
date: '2026-12-31'
tags:
- llm
- open-weight
- coding
- agentic
- mixture-of-experts
extra_model_types:
- Code
i18n_source: '9710ddf8ba66'
---

MiniMax M2は、総パラメータ数2,300億、トークンごとのアクティブが約100億のスパースなMixture of Expertsモデルです。アクティブ数が小さいため高速で安く動かせ、MiniMaxのAPI価格は入力100万トークンあたり0.30ドル、出力あたり1.20ドルです。コーディングとエージェントのワークフローを想定して作られ、ツール呼び出しの長い連鎖や、ステップの合間の思考にも対応します。重みはMIT系のライセンスでHugging Faceにあり、のちのM2.1やM2.5はこれを土台にしています。
