---
title: Qwen3-Omni
name: Qwen3-Omni
slug: qwen3-omni
subtitle: テキスト・画像・音声・動画を受け取り、テキストか音声で答えるAlibabaのオープンモデル
description: テキスト・画像・音声・動画を受け取り、テキストか音声で答えるAlibabaのオープンモデル
company: alibaba
model_type: Multimodal
logo_url: ''
product_url: https://qwen.ai/
price: Free
rank: 6
release_date: '2025-09-22'
param_count: 30B (3B active)
modality:
- text
- image
- audio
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
- Alibaba Cloud
- ModelScope
date: '2026-12-31'
tags:
- multimodal
- speech
- open-weight
- real-time
- video-understanding
extra_model_types:
- Audio
i18n_source: '440c0bc4c947'
---

Qwen3-Omniは、パラメータ数300億（アクティブは約30億）のMixture of Expertsモデルで、テキスト、画像、音声、動画を入力として受け取り、テキストまたは自然な音声で返答します。リアルタイムの会話を想定した設計で、音声認識と音声合成を別々につなぐのではなく、低い遅延で音声が返ってきます。Apache 2.0で公開されており、Instruct版、Thinking版、音声を説明するキャプション用モデルが含まれます。話し言葉は多くの言語に対応し、テキストでは100を超える言語を扱えます。
