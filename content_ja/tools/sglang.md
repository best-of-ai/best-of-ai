---
title: SGLang
name: SGLang
subtitle: プレフィックスキャッシュと構造化出力を備えた、言語モデル向けの高速なオープンソースの配信フレームワーク
slug: sglang
description: SGLangは、言語モデルとマルチモーダルモデル向けの、オープンソースの配信フレームワークでありプログラミングインターフェースです。RadixAttentionでリクエスト間のキャッシュされたプレフィックスを再利用し、構造化出力を効率よく扱い、多数のGPUにスケールします。
website: https://github.com/sgl-project/sglang
logo_url: ''
category: devtools
category_name: 開発者向け
price: Free
featured: false
rank: 6
alternatives:
- bentoml
- nvidia-nim
- ray
- baseten
- together-ai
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
- multimodal
- model_based
- fast
- community_driven
i18n_source: '872ecd544424'
---

SGLangはLMSYSとUCバークレーで、高速なランタイムであり、モデルを何度も呼び出すプログラムを書くための言語として始まりました。多くの人が使うのはランタイムの部分です。RadixAttentionは、共有されるプロンプトのプレフィックスのキャッシュを木構造で保持するため、同じシステムプロンプト、同じfew-shotの例、同じ会話履歴で始まるリクエストは、すでに終わった処理を飛ばせます。プロンプトが繰り返されるチャット、エージェントのループ、検索パイプラインで大きな効果があります。

出力をJSONスキーマや文法に合わせる制約付きデコードも、大きく遅くならずに使え、連続バッチ処理、投機的デコード、量子化、多数のGPUにまたがる並列化も備えます。非常に大きなMixture of Expertsモデルでは、エキスパート並列と、プリフィルとデコードの段階を別のマシンに分離することに対応します。OpenAI互換のサーバーを公開するため、ほとんどのクライアントコードは変更なしで動きます。

SGLangは無料のオープンソースで、複数のAIラボやクラウド事業者が本番で使っており、vLLMの代替として選ばれることも多くあります。どちらが速いかはモデルとワークロード次第なので、チームは両方を計測するのが普通です。自前で推論を運用し、スループットや信頼できる構造化出力を限界まで引き出したいエンジニアに向いています。
