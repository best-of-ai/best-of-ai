---
title: 'Muse Glimmer 1.5'
name: 'Muse Glimmer 1.5'
slug: 'muse-glimmer-1-5'
subtitle: 'Metaのオープンな30B密結合マルチモーダルモデル。ローカルでのエージェント作業とコーディング向けで、動画入力に対応しました'
description: 'Metaのオープンな30B密結合マルチモーダルモデル。ローカルでのエージェント作業とコーディング向けで、動画入力に対応しました'
company: 'meta-ai'
model_type: 'Multimodal'
logo_url: ''
product_url: 'https://research.meta.ai/blog/muse-glimmer-1-5'
price: 'Free'
rank: 7
release_date: '2026-12-18'
param_count: '30B'
context_window_tokens: 1048576
modality: [text, image, video]
open_weight: true
license: 'Apache-2.0'
api_available: false
access_methods: [Self-hosted]
runs_at_home: true
platforms: ['Hugging Face', 'dev.meta.ai']
date: '2026-12-26'
tags: [llm, multimodal, open-weights, agentic, on-device, apache-2.0]
extra_model_types: ['Code']
i18n_source: 'd6826b56ba7f'
---

Metaは2026年12月18日、Apache 2.0ライセンスでMuse Glimmer 1.5を公開しました。300億パラメータの密結合モデルで、画像と動画を入力でき、Macや、コンシューマー向けGPU 1枚のPCで動きます。Metaによると、Muse Glimmer 1.0からエージェント作業とコーディングが大きく向上し、ツール呼び出しも推論も短くなりました。推論の努力レベルはlowからxhighまで引き続き選べます。INT4とNVFP4版なら、100万トークンのコンテキストを約22 GiBのメモリで扱えます。重み、量子化版、DFlash-2ドラフターはHugging Faceとdev.meta.aiにあり、Metaはオープンソースのmuse-inferenceパッケージも公開しました。
