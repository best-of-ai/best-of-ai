---
title: Wan 2.2
name: Wan 2.2
slug: wan-2-2
subtitle: MoE構成を動画で初めて採用したAlibabaのオープンな動画モデル。5B版はRTX 4090 1枚で動作
description: MoE構成を動画で初めて採用したAlibabaのオープンな動画モデル。5B版はRTX 4090 1枚で動作
company: alibaba
model_type: Video Generation
logo_url: ''
product_url: https://github.com/Wan-Video/Wan2.2
price: Free
rank: 7
release_date: '2025-07-28'
param_count: 27B (14B active)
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
runs_at_home: true
platforms:
- Hugging Face
- ModelScope
- ComfyUI
- Alibaba Cloud
date: '2026-12-31'
tags:
- video-generation
- open-weight
- mixture-of-experts
- text-to-video
- image-to-video
i18n_source: '76e960b41cae'
---

Wan 2.2は、Alibabaが2025年7月にApache 2.0で公開したオープンソースの動画生成モデルで、Mixture of Expertsを採用した初のオープンな動画モデルです。ノイズの多い初期のデノイズ段階を担当するエキスパートと、細部を仕上げる後期段階のエキスパートの2つを使い、総パラメータ数は270億でも同時に動くのは140億です。テキストから動画、画像から動画のA14Bモデルに加え、RTX 4090 1枚で720pのクリップを作れる50億パラメータのハイブリッドモデルがあります。重みはHugging FaceとModelScopeにあり、ComfyUIも直接対応しています。
