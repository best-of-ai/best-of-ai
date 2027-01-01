---
title: OpenAI Agents SDK
name: OpenAI Agents SDK
subtitle: ハンドオフ、ガードレール、トレースを備えた、エージェント構築のためのOpenAIの軽量なオープンソースのフレームワーク
slug: openai-agents-sdk
description: OpenAI Agents SDKは、PythonとJavaScriptで使える、小さなオープンソースのフレームワークです。ツールを使い、ほかのエージェントに作業を引き継ぎ、ガードレールで入出力を検証し、トレースを記録するエージェントを作れます。OpenAIのモデルのほか、多くのモデルでも動きます。
website: https://openai.github.io/openai-agents-python/
company: openai
logo_url: ''
category: ai-agents
category_name: AIエージェント
price: Free
featured: false
rank: 7
alternatives:
- langgraph
- crewai
- autogen-ai
- smolagents
- agno-ai
date: '2026-12-31'
tags:
- ai_agent
- automation
- autonomous
- ai_assistants
- agents
- multi_agent
- task_automation
- orchestration
- agentic
- open_source
- model_based
- community_driven
i18n_source: '2a4561b76909'
---

Agents SDKは、OpenAIの以前の実験であるSwarmの、本番向けの後継です。概念の数を少なく保っていて、エージェントは指示とツールを持つモデル、ハンドオフは会話を別のエージェントに渡すこと、ガードレールは入力や出力の検証、セッションはターンをまたぐ記憶です。ランナーのループが、モデルを呼び出し、ツール呼び出しを実行し、エージェントが最終回答を出すまで続けます。

トレースが組み込まれており、各実行でモデル呼び出し、ツール呼び出し、ハンドオフが記録され、OpenAIのダッシュボードで確認したり、ほかの可観測性ツールに送ったりできます。ツールは、Pythonの関数、ウェブ検索やファイル検索のようなホスト型ツール、MCPサーバーのいずれでもよく、Realtime APIを使った音声エージェントにも対応します。名前に反して特定のプロバイダーに縛られず、互換性のあるインターフェース経由でほかのモデルも呼び出せます。

MITライセンスの無料のオープンソースで、支払うのはモデルの利用分だけです。大きなフレームワークを学ばずに、シンプルで読みやすい方法でマルチエージェントのワークフローを作りたい開発者の出発点になります。長時間動く、状態を持つグラフと、永続的な実行が必要なチームは、LangGraphのようなより重いツールのほうが合うかもしれません。
