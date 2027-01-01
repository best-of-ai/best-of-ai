---
title: Axolotl
name: Axolotl
subtitle: 多くの手法とGPUでの言語モデルのファインチューニングに対応した、設定ファイル駆動のオープンソースツール
slug: axolotl
description: Axolotlは、1つのYAML設定ファイルから言語モデルをファインチューニングする、オープンソースのフレームワークです。フルのファインチューニング、LoRAとQLoRA、選好の調整、強化学習に対応し、GPU 1枚から多数まで拡張できます。
website: https://axolotl.ai
logo_url: ''
category: devtools
category_name: 開発者向け
price: Free
featured: false
rank: 6
alternatives:
- together-ai
- amazon-sagemaker
- vertex-ai
- replicate
- weights-biases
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
- machine_learning
- nlp
- training
- model_based
- community_driven
i18n_source: '905007d444a8'
---

Axolotlの考え方はシンプルで、学習の実行をYAMLファイルに書けば、あとはツールが処理します。ファイルにはベースモデル、データセットとその形式、手法、ハイパーパラメータを書き、トークン化、サンプルのパッキング、ジョブの起動、結果の保存はAxolotlが担当します。そのため実行の再現、共有、調整が簡単で、モデルを定期的に調整する人に人気があります。

フルのファインチューニング、LoRAとQLoRA、DPOのような選好最適化、推論モデル向けの強化学習など、幅広い手法に対応します。Hugging Faceのスタックを土台に、DeepSpeedやFSDPなどによるマルチGPUとマルチノードの学習、長いコンテキスト長、量子化、多くのオープンモデルファミリーへの対応を加えています。コミュニティのレシピは、人気のモデルを始めるときの出発点になります。

Axolotlは無料のオープンソースです。Unslothのようなノートブック中心のツールより、設定に関する知識が必要ですが、その分、学習のセットアップをより細かく制御できます。レンタルのGPUや自前のサーバーでオープンモデルをファインチューニングし、その場しのぎのスクリプトでなく再現できる設定がほしい、機械学習エンジニアや小さなチームに向いています。
