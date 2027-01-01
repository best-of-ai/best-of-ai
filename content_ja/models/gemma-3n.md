---
title: Gemma 3n
name: Gemma 3n
slug: gemma-3n
subtitle: スマートフォンやノートPCで動く、Googleのオープンなオンデバイス向けマルチモーダルGemma。実効サイズは2Bと4B
description: スマートフォンやノートPCで動く、Googleのオープンなオンデバイス向けマルチモーダルGemma。実効サイズは2Bと4B
company: google-deepmind
model_type: Multimodal
logo_url: ''
product_url: https://ai.google.dev/gemma/docs/gemma-3n
price: Free
rank: 6
release_date: '2025-06-26'
param_count: E2B and E4B
modality:
- text
- image
- audio
- video
open_weight: true
license: Gemma License
api_available: true
access_methods:
- API
- Self-hosted
runs_at_home: true
platforms:
- Hugging Face
- Google AI Studio
- Ollama
- Kaggle
date: '2026-12-31'
tags:
- multimodal
- on-device
- open-weight
- mobile
- efficient
i18n_source: '365dfa07ffcf'
---

Gemma 3nは、スマートフォン、タブレット、ノートPCで動かすことを前提に作られたGemmaの世代です。E2BとE4Bの2サイズがあり、実際のパラメータ数は約50億と80億ですが、入れ子構造のMatFormerと、アクセラレータの外に置いておけるレイヤーごとの埋め込みのおかげで、メモリ使用量は20億と40億パラメータのモデル相当で動きます。テキスト、画像、音声、動画を入力として受け取ってテキストを出力し、音声認識と翻訳もこなし、テキストでは140言語に対応します。Googleは2025年6月にGemmaライセンスで重みを公開しました。
