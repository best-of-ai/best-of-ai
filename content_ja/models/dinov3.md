---
title: DINOv3
name: DINOv3
slug: dinov3
subtitle: 70億パラメータ、17億枚のラベルなし画像まで拡張された、Metaの自己教師あり学習の視覚バックボーン
description: 70億パラメータ、17億枚のラベルなし画像まで拡張された、Metaの自己教師あり学習の視覚バックボーン
company: meta-ai
model_type: Multimodal
logo_url: ''
product_url: https://ai.meta.com/dinov3/
price: Free
rank: 6
release_date: '2025-08-14'
param_count: 7B
modality:
- image
open_weight: true
license: DINOv3 License
api_available: false
access_methods:
- Self-hosted
runs_at_home: true
platforms:
- Hugging Face
- GitHub
date: '2026-12-31'
tags:
- computer-vision
- self-supervised
- open-weight
- backbone
- meta
i18n_source: '310818bd033a'
---

DINOv3は、Metaが2025年8月14日に公開した、第3世代の自己教師あり視覚モデルです。人間のラベルなしの約17億枚の画像で70億パラメータの教師モデルを学習し、そこからViTとConvNeXtの両方で、より小さなモデルのファミリーに蒸留しています。ハードウェアに合わせてサイズを選べます。バックボーンを固定したままでも、セグメンテーション、深度推定、物体検出のような密な予測タスクで特徴量がよく働き、Metaは複数の分野で専用システムに並ぶか上回るとしています。商用利用を認める独自のDINOv3ライセンスで公開されています。
