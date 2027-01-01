---
title: Qwen3-VL
name: Qwen3-VL
slug: qwen3-vl
subtitle: 画像・動画・画面操作エージェントに対応する、Alibabaのオープンなビジョン言語モデル
description: 画像・動画・画面操作エージェントに対応する、Alibabaのオープンなビジョン言語モデル
company: alibaba
model_type: Multimodal
logo_url: ''
product_url: https://qwen.ai/
price: Free
rank: 6
release_date: '2025-09-23'
param_count: 235B (22B active)
context_window_tokens: 262144
modality:
- text
- image
- video
open_weight: true
license: Apache 2.0
api_available: true
access_methods:
- API
- Self-hosted
runs_at_home: false
platforms:
- Hugging Face
- Alibaba Cloud
- ModelScope
date: '2026-12-31'
tags:
- vision-language
- open-weight
- multimodal
- video-understanding
- agentic
extra_model_types:
- Reasoning
i18n_source: 'e021132fb1a1'
---

Qwen3-VLは、AlibabaのQwen3ファミリーのビジョン言語モデルです。公開されているフラッグシップは総パラメータ数2,350億でアクティブは220億です。軽いハードウェア向けに、より小さいDenseとMixture of Expertsのサイズも用意されています。いずれもApache 2.0で、Instruct版とThinking版があります。画像、長い文書、動画を読み取り、物体の位置を特定でき、ビジュアルエージェントとしてスマートフォンやデスクトップの画面を操作することもできます。ネイティブのコンテキスト長は256Kトークンで、約100万まで拡張でき、長い動画や大量の文書も扱えます。
