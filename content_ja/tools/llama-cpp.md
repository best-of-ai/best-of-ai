---
title: llama.cpp
name: llama.cpp
subtitle: ノートPC、スマートフォン、サーバーで、少ない設定で大規模言語モデルを動かすC/C++の推論エンジン
slug: llama-cpp
description: llama.cppは、言語モデルをローカルで動かすためのオープンソースのエンジンです。コンパクトなGGUF形式と量子化により、大きなモデルを少ないメモリに収め、CPUとほとんどのGPUで動作し、OpenAI互換のサーバーも含みます。
website: https://github.com/ggml-org/llama.cpp
logo_url: ''
category: devtools
category_name: 開発者向け
price: Free
featured: false
rank: 9
alternatives:
- ollama
- lm-studio
- jan-ai
- gpt4all
- openvino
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
i18n_source: '4ca14b2ad73b'
---

llama.cppは、普通のコンピューターで言語モデルを動かすことを現実的にしたプロジェクトです。依存の少ないC/C++で書かれ、GGUF形式のモデルを読み込み、CPU、MetalによるApple Silicon、NVIDIA、AMD、Vulkanなどのバックエンドで動かします。重み1つあたり数ビットまで下げる強力な量子化によって、モデルに必要なメモリが小さくなり、かつてはデータセンター向けのカードが必要だったモデルを、ノートPCやスマートフォンで動かせます。

ライブラリのほかに、チャット、ベンチマーク、モデル変換のためのコマンドラインツールと、OpenAI互換のAPIと簡単なWebインターフェースを備えた軽量サーバーのllama-serverが付属します。GPUとCPUのメモリへのモデルの分割、文法で制約した出力、投機的デコード、マルチモーダルモデルに対応し、新しいアーキテクチャは多くの場合、公開から数日で追加されます。

人気のローカルツールの多くがこれを土台にしています。Ollama、LM Studio、Janはいずれも、推論にllama.cppか、その基盤のggmlライブラリを使っているので、直接使えば、ラッパーなしで同じエンジンを使えます。無料のオープンソースで、オプション、ビルド、性能を自分で制御したいときに適した選択です。パッケージ化されたアプリよりは扱いやすさで劣り、バイナリのビルドやダウンロード、モデルファイルの管理を自分で行う必要があります。
