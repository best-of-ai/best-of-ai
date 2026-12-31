---
title: 'MiniMax M4'
name: 'MiniMax M4'
slug: 'minimax-m4'
subtitle: 'MiniMax最大のモデルで、総パラメータ2.74兆、コンテキスト100万トークンのネイティブマルチモーダルMoEです'
description: 'MiniMax最大のモデルで、総パラメータ2.74兆、コンテキスト100万トークンのネイティブマルチモーダルMoEです'
company: 'minimax-ai'
model_type: 'Multimodal'
logo_url: ''
product_url: 'https://www.minimax.io/blog/m4'
price: 'Paid'
rank: 8
release_date: '2026-12-04'
param_count: '2.74T (MoE, 66B active)'
context_window_tokens: 1000000
modality: [text, image]
open_weight: false
license: 'Proprietary'
input_price_usd_per_m: 0.8
output_price_usd_per_m: 3.1
api_available: true
access_methods: [API, Chat UI]
runs_at_home: false
platforms: ['MiniMax API Platform']
date: '2026-12-17'
tags: [llm, multimodal, frontier-model, agentic, coding]
extra_model_types: ['Reasoning']
i18n_source: '990236a59cdd'
---

MiniMaxは2026年12月上旬に、これまで訓練した中で最も高性能なモデルとしてM4を発表しました。ネイティブにマルチモーダルで、総パラメータは2.74兆、トークンごとのアクティブパラメータは660億、コンテキストウィンドウは100万トークンです。68層すべてのアテンションに新しいスパースアテンションを採用し、トークンあたりのKVキャッシュ必要量を4分の1に減らしています。MiniMaxによると、Huawei AscendやT-Headのアクセラレーターを含む複数のチップ系列で訓練と提供を行っています。重みはまだ公開されておらず、社内および第三者の安全性評価を終えたうえで数週間以内にオープンソース化するとしています。APIの料金は入力100万トークンあたり0.80ドル、出力3.10ドルと報じられています。
