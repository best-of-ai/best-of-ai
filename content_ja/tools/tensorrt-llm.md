---
title: TensorRT-LLM
name: TensorRT-LLM
subtitle: NVIDIA GPUで大規模言語モデルを高速に推論するための、NVIDIAのオープンソースのライブラリ
slug: tensorrt-llm
description: TensorRT-LLMは、NVIDIA GPU上で大規模言語モデルを最適化して実行する、NVIDIAのオープンソースのライブラリです。調整されたカーネル、低精度形式への量子化、インフライトバッチ処理、マルチGPUの並列化を提供し、NVIDIAの推論製品の土台になっています。
website: https://github.com/NVIDIA/TensorRT-LLM
company: nvidia
logo_url: ''
category: devtools
category_name: 開発者向け
price: Free
featured: false
rank: 6
alternatives:
- nvidia-nim
- bentoml
- ray
- baseten
- nvidia-cuda
date: '2026-12-31'
tags:
- developer_tools
- code_generation
- infrastructure
- deployment
- development
- devops
- ci_cd
- cloud
- api
- open_source
- nlp
- model_based
- community_driven
i18n_source: 'b05344cdfad4'
---

TensorRT-LLMは、NVIDIAが言語モデル向けの推論の最適化を集約している場所です。モデルを定義して構築するPython API、高度に調整されたアテンションのカーネル、ページ化されたキー・バリューのキャッシュ、インフライトバッチ処理、投機的デコード、最近のGPUでのFP8やFP4のような低精度形式への対応を備えます。目標は、NVIDIAのハードウェアで毎秒のトークン数を最大に、トークンあたりのコストを最小にすることです。

1つのモデルを多数のGPUとノードで動かすための、テンソル並列、パイプライン並列、エキスパート並列に対応し、最大級のMixture of Expertsモデルで重要になります。NVIDIA NIMのマイクロサービスの中核エンジンで、Triton Inference ServerやDynamoの配信フレームワークと連携し、独自のサーバー経由でも使えます。人気のオープンモデルの多くには、すぐ使える設定があります。

ライブラリは無料のオープンソースで、NVIDIA GPUでしか動かないのが代償です。vLLMやSGLangと比べると、よくサポートされているモデルではNVIDIAのハードウェアで速くなることがある一方、セットアップはより難しく、NVIDIAのツールとの結びつきも強くなります。NVIDIAで標準化していて、GPUから最後の一滴まで性能を引き出したいチームに向いています。
