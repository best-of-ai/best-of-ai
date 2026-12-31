---
title: 'Nemotron 3.5 Decision'
name: 'Nemotron 3.5 Decision'
slug: 'nemotron-3-5-decision'
subtitle: 'NVIDIA初の判断モデルで、テキストではなく選択肢ごとの確率を返すオープンな8Bモデルです'
description: 'NVIDIA初の判断モデルで、テキストではなく選択肢ごとの確率を返すオープンな8Bモデルです'
company: 'nvidia'
model_type: 'Language'
logo_url: ''
product_url: 'https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/'
price: 'Free'
rank: 5
release_date: '2026-12-15'
param_count: '8B'
context_window_tokens: 128000
modality: [text]
open_weight: true
license: 'OpenMDW-1.1'
api_available: false
access_methods: [Self-hosted]
runs_at_home: true
platforms: ['Hugging Face']
date: '2026-12-17'
tags: [decision-model, open-weights, agents, small-model]
i18n_source: '572bb5de4cd2'
---

Nemotron 3.5 Decisionは、2026年12月15日に公開されたNVIDIAのオープンでカスタマイズ可能な判断モデルです。パラメータは約85億でMinistral 3をベースにしており、最大128Kトークンの入力を受け付けます。状態、質問、選択肢のリストをまとめて読み込み、テキストを生成せずに各選択肢の確率を返します。NVIDIAは、ツールのルーティング、安全性チェック、トリアージといった範囲の決まったエージェントの判断向けと位置づけ、Hugging Face上で50億〜100億パラメータの中で最速のモデルだとしています。重みはOpenMDW-1.1ライセンスで公開され、自分のデータでファインチューニングできます。
