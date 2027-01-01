---
title: Unsloth
name: Unsloth
subtitle: 言語モデルをより速く、はるかに少ないGPUメモリでファインチューニングする、オープンソースのライブラリ
slug: unsloth
description: Unslothは、言語モデルのファインチューニングと強化学習のための、オープンソースのツールキットです。手書きのGPUカーネルで学習を速め、メモリ使用量を減らすため、大きなモデルを、1枚のコンシューマー向けGPUや無料のクラウドGPUで調整できます。
website: https://unsloth.ai
logo_url: ''
category: devtools
category_name: 開発者向け
price: Freemium
featured: false
rank: 7
alternatives:
- together-ai
- fireworks-ai
- amazon-sagemaker
- vertex-ai
- replicate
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
- free_tier
- cloud_based
- nlp
- training
- model_based
i18n_source: 'ed21d7bdfc56'
---

Unslothが狙うのは、ファインチューニングには多くの人が持っている以上のGPUメモリが必要になる、という身近な問題です。このプロジェクトは、アテンションや逆伝播のような学習の重い部分を最適化したカーネルとして書き直し、精度を変えずに、約2倍の速度とメモリの大幅な削減を報告しています。実際には、70億〜700億パラメータ級のモデルを、GPU 1枚や、ノートブックサービスの無料GPUで調整できるということです。

Hugging Faceのエコシステムと連携し、Llama、Qwen、Gemma、DeepSeekなどの人気のオープンモデル、LoRAとフルファインチューニング、推論モデルに使われる強化学習の手法に対応します。手順を追えるColabやKaggleのノートブックが用意され、モデルはllama.cppやOllama向けにGGUFへエクスポートしたり、標準的な形式で保存したりできます。新しいモデルが出ると、すぐに量子化版を公開することもあります。

中核のライブラリは無料のオープンソースで、より高速なマルチGPU学習やエンタープライズ向けサポートのための有料プランがあります。クラスターを借りずに、自分のデータにモデルを合わせたい開発者、研究者、愛好家に向いています。大規模な事前学習を行う人は、これからもより重いフレームワークを使うでしょう。
