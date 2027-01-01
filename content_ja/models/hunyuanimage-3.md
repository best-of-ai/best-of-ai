---
title: HunyuanImage 3.0
name: HunyuanImage 3.0
slug: hunyuanimage-3
subtitle: テンセントの800億パラメータのオープンな画像モデル。最大級のオープン画像生成モデルの1つで、ネイティブなマルチモーダルMoE
description: テンセントの800億パラメータのオープンな画像モデル。最大級のオープン画像生成モデルの1つで、ネイティブなマルチモーダルMoE
company: tencent
model_type: Image Generation
logo_url: ''
product_url: https://github.com/Tencent-Hunyuan/HunyuanImage-3.0
price: Free
rank: 6
release_date: '2025-09-28'
param_count: 80B (13B active)
modality:
- text
- image
open_weight: true
license: Tencent Hunyuan Community License
api_available: true
access_methods:
- API
- Self-hosted
runs_at_home: false
platforms:
- Hugging Face
- GitHub
- Tencent Cloud
date: '2026-12-31'
tags:
- image-generation
- open-weight
- mixture-of-experts
- multimodal
- tencent
extra_model_types:
- Multimodal
i18n_source: '47cc1a36e544'
---

HunyuanImage 3.0は、テンセントが2025年9月末に公開したオープンソースの画像生成モデルです。一般的な拡散トランスフォーマーではなく、ネイティブなマルチモーダルの自己回帰モデルで、総パラメータ数800億、トークンあたりのアクティブ約130億の1つのMixture of Expertsネットワークが、言語の理解と画像の生成の両方を担います。テンセントは公開時点で最大のオープン画像モデルと説明し、プロンプトへの追従、何を描くかについての知識に基づく推論、画像内の文字の描画に強みがあるとしています。重みとコードはTencent Hunyuan Community Licenseで公開されており、動かすにはメモリの大きいGPUが複数必要です。
