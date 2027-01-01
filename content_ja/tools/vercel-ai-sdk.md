---
title: Vercel AI SDK
name: Vercel AI SDK
subtitle: 多くのAIプロバイダーに1つのAPIでつなげ、ストリーミングのチャットUIフックと型付きの構造化出力を備えた、TypeScriptのツールキット
slug: vercel-ai-sdk
description: AI SDKは、WebアプリにAI機能を組み込むための、VercelのオープンソースのTypeScriptツールキットです。多くのモデルプロバイダーに1つのインターフェースでつなぎ、React、Vue、Svelte、Angularのインターフェースへ応答をストリーミングし、ツール呼び出し、構造化出力、エージェントに対応します。
website: https://ai-sdk.dev
company: vercel
logo_url: ''
category: devtools
category_name: 開発者向け
price: Free
featured: false
rank: 7
alternatives:
- langchain
- litellm
- llamaindex
- mastra
- openrouter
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
- model_based
- community_driven
i18n_source: '3faec3dccefb'
---

AI SDKは、言語モデルをWebアプリの裏に置くときの配管の問題を解決します。中核のライブラリには、generateText、streamText、generateObjectなどの関数があり、モデルがOpenAI、Anthropic、Google、Mistral、ローカルサーバーのどれでも同じ書き方なので、プロバイダーの切り替えは1行の変更で済みます。構造化出力はスキーマに照らして検証され、あいまいな文字列ではなく、型付きのオブジェクトが得られます。

インターフェース側では、useChatやuseCompletionなどのフックが、ReactなどのフレームワークでトークンのストリーミングやメッセージのState、再試行、ツールの結果を扱い、チャットUIの定型コードを大きく減らします。ツール呼び出し、複数ステップのエージェントのループ、MCPクライアント、画像と音声の生成、埋め込み、キャッシュとガードレール用のミドルウェアにも対応します。Node、エッジのランタイム、サーバーレスのプラットフォームで動きます。

無料のオープンソースで、支払うのはモデルプロバイダーだけです。Vercelが保守しており、どこでも動きますが、例はNext.jsとVercelのAI Gatewayに寄っています。Webプロダクトにチャットや生成の機能を組み込むJavaScriptとTypeScriptのチームには当然の選択で、Python中心の開発にはあまり関係がありません。
