---
title: Parakeet TDT
name: Parakeet TDT
slug: parakeet-tdt
subtitle: Hugging FaceのOpen ASRリーダーボードで首位に立った、NVIDIAのオープンな0.6B音声認識モデル
description: Hugging FaceのOpen ASRリーダーボードで首位に立った、NVIDIAのオープンな0.6B音声認識モデル
company: nvidia
model_type: Audio
logo_url: ''
product_url: https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2
price: Free
rank: 6
release_date: '2025-05-01'
param_count: 0.6B
modality:
- audio
- text
open_weight: true
license: CC-BY-4.0
api_available: true
access_methods:
- API
- Self-hosted
runs_at_home: true
platforms:
- Hugging Face
- NVIDIA NIM
- NVIDIA NeMo
date: '2026-12-31'
tags:
- speech-recognition
- asr
- open-weight
- transcription
- nvidia
i18n_source: 'd6b74ad7fe7b'
---

Parakeet TDT 0.6Bは、FastConformerエンコーダと、トークンと継続時間を扱うトランスデューサデコーダで作られた、NVIDIAのオープンソースの自動音声認識モデルです。2025年5月のv2は、句読点と大文字小文字の自動付与、単語単位のタイムスタンプ付きで英語を書き起こし、単語誤り率が約6%でHugging FaceのOpen ASRリーダーボードの首位に立ちました。Whisper系のモデルよりはるかに高速です。2025年8月のv3で、ヨーロッパの25言語に対応しました。重みはCC-BY-4.0ライセンスで、モデルはNVIDIA NeMoツールキットの一部です。
