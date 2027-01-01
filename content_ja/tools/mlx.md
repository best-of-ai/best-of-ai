---
title: MLX
name: MLX
subtitle: ユニファイドメモリを活かして、Appleシリコン上で機械学習を高速に実行するための、Appleのオープンソースの配列フレームワーク
slug: mlx
description: MLXは、Appleの機械学習研究チームによる、Appleシリコン向けのオープンソースの配列フレームワークです。ユニファイドメモリを使って、CPUとGPUで配列を同じ場所に置き、NumPyやPyTorchに近いAPIを提供し、Mac上のローカルモデルの大きなエコシステムを支えています。
website: https://github.com/ml-explore/mlx
company: apple
logo_url: ''
category: devtools
category_name: 開発者向け
price: Free
featured: false
rank: 7
alternatives:
- ollama
- lm-studio
- jan-ai
- openvino
- gpt4all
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
- collaboration
- machine_learning
- model_based
- community_driven
i18n_source: 'cd39304d9232'
---

MLXは、自社のチップでモデルを実行・学習させるにはどうすればよいか、というAppleの答えです。MLXの配列はユニファイドメモリに置かれるため、CPUとGPUがデータをやり取りせずに同じデータを扱え、これはAppleシリコンの作りに合っています。計算は遅延評価で、関数のコンパイルもでき、PythonとSwiftの使い慣れたインターフェースのほか、C++とCのAPIがあり、NumPyに似たAPIと、PyTorchに似た上位のパッケージを備えます。

言語モデルでは、mlx-lmが要になります。Hugging Faceのモデルをダウンロード、量子化、実行、ファインチューニングできるパッケージで、LoRAに対応します。画像生成、音声、視覚言語モデル向けの別のパッケージもあり、Mac上の多くのアプリやツールがMLXをエンジンにしています。人気のオープンモデルについては、公開から間もなくコミュニティが複数の量子化レベルでMLX版を公開します。

MLXは、MITライセンスの無料のオープンソースです。Macで作業し、ローカルで最高の速度がほしい開発者や研究者にとって自然な選択で、十分なメモリのMacなら、一般的なコンシューマー向けグラフィックスカードに載らないほど大きなモデルも動かせます。NVIDIA GPUでの大規模な学習は対象ではありませんが、最近の取り組みでCUDAへの対応も加わりました。
