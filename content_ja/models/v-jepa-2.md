---
title: V-JEPA 2
name: V-JEPA 2
slug: v-jepa-2
subtitle: 動画から学び、タスク別の学習なしにロボットの動作を計画する、Metaの1.2B世界モデル
description: 動画から学び、タスク別の学習なしにロボットの動作を計画する、Metaの1.2B世界モデル
company: meta-ai
model_type: Multimodal
logo_url: ''
product_url: https://ai.meta.com/vjepa/
price: Free
rank: 5
release_date: '2025-06-11'
param_count: 1.2B
modality:
- video
- image
open_weight: true
license: MIT
api_available: false
access_methods:
- Self-hosted
runs_at_home: true
platforms:
- Hugging Face
- GitHub
date: '2026-12-31'
tags:
- world-model
- video
- robotics
- self-supervised
- open-weight
i18n_source: '251532223a4f'
---

V-JEPA 2は、Metaが2025年6月に公開した動画向けの世界モデルです。パラメータ数は約12億で、100万時間を超えるインターネット動画で学習し、ピクセル単位ではなく抽象的な特徴空間で、シーンの次に何が起きるかを予測します。Metaはさらに、62時間未満のロボットデータで学習した、行動に条件づけた小さなバージョンV-JEPA 2-ACを加えました。これにより、ロボットアームが追加の学習なしに、新しい研究室で見たことのない物体をつかんで置けます。コードと重みは公開されており、Metaは物理世界を理解して計画するエージェントに向けた一歩と位置づけています。
