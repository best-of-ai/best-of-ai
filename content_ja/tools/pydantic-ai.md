---
title: Pydantic AI
name: Pydantic AI
subtitle: 検証済みの構造化出力を備えた、Pydanticチームによる型安全なPythonのエージェントフレームワーク
slug: pydantic-ai
description: Pydantic AIは、Pydanticを作ったチームによる、エージェントを作るためのPythonフレームワークです。型ヒントとPydanticのモデルで、入力、ツールの引数、構造化出力を検証し、多くのモデルプロバイダーで動き、可観測性プラットフォームのLogfireと連携します。
website: https://ai.pydantic.dev
logo_url: ''
category: ai-agents
category_name: AIエージェント
price: Free
featured: false
rank: 6
alternatives:
- langchain
- langgraph
- crewai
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
- collaboration
- integrations
- model_based
i18n_source: 'ab65158da2f5'
---

Pydantic AIは、言語モデルを使った開発を、普通の、型のしっかりしたPythonのように感じさせることを目指しています。エージェントは、モデル、指示、呼び出せるツール、返すべき結果の型で宣言し、フレームワークはモデルの出力をその型に照らして検証し、合わなければ再試行します。すでにPydanticやFastAPIを使っているなら、パターンになじみがあり、実行する前にエディターが多くの間違いを見つけてくれます。

特定のモデルに縛られず、OpenAI、Anthropic、Google、Mistral、Ollamaなど多くのプロバイダーに対応します。ツールにデータベース接続や設定を渡す依存性注入、構造化出力のストリーミング、MCPへの対応、エージェントの動作をテストする評価ライブラリなどの機能があります。長時間の作業では、Temporalのような永続実行のツールと連携でき、明示的な制御フローが必要なときはグラフも使えます。

フレームワークはMITライセンスの無料のオープンソースです。Pydanticの会社は、エージェントの実行をトレースする可観測性サービスのLogfireも提供していますが、使うかどうかは任意です。型安全性とテストのしやすさを重視し、大きなエージェントフレームワークより軽いものがほしいPython開発者に向いています。すぐ使える連携のエコシステムは、LangChainより小さめです。
