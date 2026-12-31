---
title: 'Qwen4-35B-A3B'
name: 'Qwen4-35B-A3B'
slug: 'qwen4-35b-a3b'
subtitle: 'Alibabaのオープンウェイト版Qwen4モデルで、総パラメータ350億、アクティブ約38億のマルチモーダルMoEです'
description: 'Alibabaのオープンウェイト版Qwen4モデルで、総パラメータ350億、アクティブ約38億のマルチモーダルMoEです'
company: 'alibaba'
model_type: 'Multimodal'
logo_url: ''
product_url: 'https://huggingface.co/blog/qwen4'
price: 'Free'
rank: 6
release_date: '2026-12-04'
param_count: '35B (MoE, 3.8B active)'
context_window_tokens: 1000000
modality: [text, image, video]
open_weight: true
license: 'Apache-2.0'
api_available: false
access_methods: [Self-hosted]
runs_at_home: true
platforms: ['Hugging Face']
date: '2026-12-17'
tags: [llm, multimodal, open-weights, moe, small-model]
i18n_source: 'ed1dbb163d9b'
---

Qwen4-35B-A3Bは、Alibabaが2026年12月上旬にApache-2.0ライセンスで公開した、Qwen4シリーズ初のオープンウェイトモデルです。256のルーティング対象エキスパートを持つネイティブマルチモーダルのMixture-of-Expertsモデルで、総パラメータは約350億、トークンごとのアクティブは約38億です。テキスト、画像、動画を入力でき、ネイティブのコンテキストウィンドウは100万トークンです。Gated DeltaNet層とQwen Sparse Attentionを組み合わせ、推論の強度を調整できます。Hugging Faceによると、transformers、llama.cpp、vLLM、SGLang、MLXが初日から対応しており、コミュニティからは量子化版が1枚のコンシューマー向けGPUで動くという報告があります。
