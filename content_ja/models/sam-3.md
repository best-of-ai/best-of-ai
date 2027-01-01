---
title: SAM 3
name: SAM 3
slug: sam-3
subtitle: テキストで指定した概念に当てはまるすべてのインスタンスを見つけてマスクする、MetaのSegment Anythingモデル
description: テキストで指定した概念に当てはまるすべてのインスタンスを見つけてマスクする、MetaのSegment Anythingモデル
company: meta-ai
model_type: Multimodal
logo_url: ''
product_url: https://ai.meta.com/sam3/
price: Free
rank: 7
release_date: '2025-11-19'
param_count: Undisclosed
modality:
- text
- image
- video
open_weight: true
license: SAM License
api_available: true
access_methods:
- API
- Self-hosted
runs_at_home: true
platforms:
- Hugging Face
- GitHub
- Segment Anything Playground
date: '2026-12-31'
tags:
- computer-vision
- segmentation
- open-weight
- video
- meta
i18n_source: '4ce59a783e37'
---

SAM 3は、Metaが2025年11月19日に公開した3代目のSegment Anythingモデルです。これまでのバージョンは、クリックした対象を切り出すものでした。SAM 3は、プロンプトで指定できる概念のセグメンテーションを加えています。「黄色いスクールバス」のような短い名詞句を入力するか、例となる画像を見せると、画像や動画の中で一致するインスタンスをすべて検出し、切り出し、追跡します。SAM 2のクリック、ボックス、マスクのプロンプトにも引き続き対応します。Metaは、1枚の画像から物体や人物を3Dで再構築するSAM 3Dと同時に公開し、どちらもSegment Anything Playgroundで使えます。
