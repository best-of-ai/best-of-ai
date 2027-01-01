---
title: vLLM
name: vLLM
subtitle: PagedAttentionを軸にした、大規模言語モデルを配信するための高スループットなオープンソースエンジン
slug: vllm
description: vLLMは、言語モデルのオープンソースの推論・配信エンジンです。リクエストを継続的にバッチ化し、PagedAttentionでGPUメモリを管理し、OpenAI互換のAPIを公開し、NVIDIA、AMDなどのアクセラレーターで動きます。
website: https://vllm.ai
logo_url: ''
category: devtools
category_name: 開発者向け
price: Free
featured: false
rank: 8
alternatives:
- ollama
- bentoml
- nvidia-nim
- ray
- baseten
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
- api_available
- nlp
- model_based
- community_driven
i18n_source: '5e0dd51a1490'
---

vLLMはUCバークレーで始まり、オープンなモデルを本番で提供する標準的な方法の1つになりました。中心的なアイデアであるPagedAttentionは、OSがメモリをページ分割するように、アテンションのキャッシュを小さなブロックで保存し、従来の方法よりGPUメモリの無駄をずっと減らします。待たずに実行中のバッチへ新しいリクエストを加える連続バッチ処理と組み合わせることで、GPU1枚あたりに、はるかに多くのユーザーを処理できます。

実際には、Hugging Faceのモデルを指定してサーバーを起動し、OpenAI互換のAPIで呼び出すだけなので、既存のクライアントコードはほとんど変更せずに動きます。量子化モデル、多数のGPUにまたがるテンソル並列とパイプライン並列、投機的デコード、プレフィックスキャッシュ、マルチモーダルモデルとMixture of Expertsモデルに対応し、新しいモデルファミリーも多くの場合、すぐにサポートされます。対応ハードウェアはNVIDIA以外に、AMDのGPU、TPU、そのほかのアクセラレーターに広がっています。

vLLMはApache 2.0で無料で使え、PyTorch Foundationがホストしており、多くの企業が貢献しています。単一のGPUマシンから大規模クラスターまで、自前で推論を運用するチーム向けです。ローカルモデルとチャットするだけならOllamaやllama.cppのほうが簡単で、vLLMは趣味の用途には過剰ですが、スループットやトークンあたりのコストが重要になったときの定番の出発点です。
