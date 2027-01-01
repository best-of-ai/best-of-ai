---
title: Nemotron Nano 2
name: Nemotron Nano 2
slug: nemotron-nano-2
subtitle: 長い出力を速く生成できる、Mamba-Transformerのハイブリッド構成を採用したNVIDIAの小型オープン推論モデル
description: 長い出力を速く生成できる、Mamba-Transformerのハイブリッド構成を採用したNVIDIAの小型オープン推論モデル
company: nvidia
model_type: Reasoning
logo_url: ''
product_url: https://research.nvidia.com/labs/adlr/NVIDIA-Nemotron-Nano-2/
price: Free
rank: 5
release_date: '2025-08-18'
param_count: 9B and 12B
context_window_tokens: 128000
modality:
- text
open_weight: true
license: NVIDIA Open Model License
api_available: true
access_methods:
- API
- Self-hosted
runs_at_home: true
platforms:
- Hugging Face
- NVIDIA NIM
date: '2026-12-31'
tags:
- llm
- open-weight
- reasoning
- mamba
- efficient
extra_model_types:
- Language
i18n_source: 'df596656561b'
---

Nemotron Nano 2は、NVIDIAの小型推論モデルのファミリーで、120億パラメータのベースから蒸留した90億パラメータのチャットモデルがあります。自己アテンション層の大半をMamba-2層に置き換えており、モデルが長い思考の連鎖を書くときも生成が速いままです。NVIDIAは、推論ワークロードでQwen3-8Bの最大6倍のスループットを、同等以上の精度で出せるとしています。GPU 1枚で128Kトークンのコンテキストを扱え、実行時に思考の予算に上限を設けられ、事前学習データの多くもNVIDIA Open Model Licenseのもとで公開されています。
