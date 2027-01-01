---
title: DSPy
name: DSPy
subtitle: 言語モデルをプログラミングし、プロンプトを自動で最適化する、スタンフォードのオープンソースのフレームワーク
slug: dspy
description: DSPyは、スタンフォードNLPによる、言語モデルのプログラムを作るためのオープンソースのフレームワークです。各ステップの役割を型付きのシグネチャとして宣言してモジュールを組み合わせると、自分で定義した指標に対して、オプティマイザーがプロンプト、例、重みを調整します。
website: https://dspy.ai
logo_url: ''
category: devtools
category_name: 開発者向け
price: Free
featured: false
rank: 6
alternatives:
- langchain
- llamaindex
- haystack
- promptfoo
- humanloop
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
- nlp
- model_based
- community_driven
i18n_source: '8383b5d23c36'
---

DSPyは、手書きのプロンプトは壊れやすい、という不満から出発しています。モデルやデータを変えると、プロンプトが効かなくなります。プロンプトの文章を書く代わりに、入力と出力を示すシグネチャ（たとえば質問と短い答え）を書き、Predict、ChainOfThought、ReActなどのモジュールを選びます。フレームワークがそれを、使っているモデル用のプロンプトに変換するので、同じプログラムを別のモデルで動かせます。

特徴は最適化です。いくつかの例と出力を採点する指標を渡すと、MIPROv2やGEPAのようなオプティマイザーが、より良い指示とfew-shotの例を探したり、重みをファインチューニングしたりして、スコアを上げます。検索拡張生成、分類、エージェントのループのようなパイプラインを、体系的に改善しやすくなり、モデルの切り替えも、書き直しではなく再最適化で済みます。

DSPyはMITライセンスの無料のオープンソースで、LiteLLMを通じてほとんどのモデルプロバイダーで動きます。指標と評価セットで考えることに抵抗がない人には報われますが、モデルを直接呼び出すより学習の坂は急です。測定できるタスクとラベル付きデータが少しあるチームが、最も恩恵を受けます。
