---
title: 'Amazon Ergo'
name: 'Amazon Ergo'
slug: 'amazon-ergo'
subtitle: 'Amazon初のオープンウェイトモデルで、ソフトウェア開発と長時間稼働するエージェント向けの1.1兆パラメータMoEです'
description: 'Amazon初のオープンウェイトモデルで、ソフトウェア開発と長時間稼働するエージェント向けの1.1兆パラメータMoEです'
company: 'amazon'
model_type: 'Code'
logo_url: ''
product_url: 'https://aws.amazon.com/products/ergo/'
price: 'Free'
rank: 7
release_date: '2026-12-01'
param_count: '1.1T (MoE, 55B active)'
context_window_tokens: 1000000
modality: [text]
open_weight: true
license: 'Amazon Ergo Open-Weights License'
input_price_usd_per_m: 1
output_price_usd_per_m: 3
api_available: true
access_methods: [Self-hosted, API]
runs_at_home: false
platforms: ['Amazon Bedrock', 'Hugging Face']
date: '2026-12-17'
tags: [llm, coding, agentic, open-weights, moe]
extra_model_types: ['Reasoning']
i18n_source: 'e8866a0a9fc4'
---

Amazonは2026年12月1日のAWS re:Inventで、ソフトウェア開発と長時間のエージェント作業向けのオープンウェイト推論モデルとしてErgoを公開しました。総パラメータ1.1兆、トークンごとのアクティブパラメータ550億のMixture-of-Expertsモデルで、コンテキストウィンドウは100万トークン、出力は最大12万8000トークンです。重みはAmazon Ergo Open-Weights Licenseのもとで無料でダウンロードでき、商用利用は可能ですが、OSIが定めるオープンソースライセンスではありません。Amazon Bedrockでは入力100万トークンあたり1ドル、出力3ドルで、AWSは毎秒約400出力トークンとしています。Amazon自身のベンチマークでは、コーディングのテストで米国のオープンウェイトモデルの中で1位とされていますが、公開ベンチマークの一部ではKimi K3.1 Proのスコアのほうが高くなっています。
