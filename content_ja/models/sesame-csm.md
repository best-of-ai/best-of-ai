---
title: Sesame CSM
name: Sesame CSM
slug: sesame-csm
subtitle: MayaとMilesの声を支える、Sesameのオープンな10億パラメータの会話向け音声モデル
description: MayaとMilesの声を支える、Sesameのオープンな10億パラメータの会話向け音声モデル
company: sesame
model_type: Audio Generation
logo_url: ''
product_url: https://github.com/SesameAILabs/csm
price: Free
rank: 5
release_date: '2025-03-13'
param_count: 1B
modality:
- text
- audio
open_weight: true
license: Apache 2.0
api_available: false
access_methods:
- Self-hosted
runs_at_home: true
platforms:
- Hugging Face
- GitHub
date: '2026-12-31'
tags:
- text-to-speech
- conversational
- open-weight
- speech
- audio-generation
i18n_source: '85d5590a1024'
---

CSM（Conversational Speech Model）は、Sesameが重みを公開している音声生成モデルです。1B版はLlama系のバックボーンと小さな音声デコーダを組み合わせ、テキストから音声を作りながら、それまでのやり取りの音声も読み取ります。そのため、1行ずつ独立して読み上げるのではなく、会話の調子やリズムに合わせた声になります。2025年3月にApache 2.0で公開された研究向けのモデルで、完成した製品というより声を作るためのベースです。Sesameのデモの声は、より大きなモデルで動いています。生成できるのは主に英語で、他の言語への対応は限られています。
