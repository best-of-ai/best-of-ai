---
title: Strands Agents
name: Strands Agents
subtitle: モデル主導の方式で、数行のコードでエージェントを作れる、AWSのオープンソースのSDK
slug: strands-agents
description: Strands Agentsは、AIエージェントを作るための、AWSのオープンソースのSDKです。言語モデル自身が計画してツールを選ぶモデル主導の方式で、多くのモデルプロバイダーとMCPに対応し、ノートパソコンから、Bedrock AgentCoreなどのAWSのサービスまで動かせます。
website: https://strandsagents.com
company: amazon
logo_url: ''
category: ai-agents
category_name: AIエージェント
price: Free
featured: false
rank: 5
alternatives:
- langgraph
- crewai
- autogen-ai
- smolagents
- amazon-bedrock-agentcore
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
- nlp
- model_based
- community_driven
i18n_source: '8f3bd8626207'
---

Strands Agentsは、今のモデルなら自分で計画してツールを選べるという考え方に立っているため、開発者はフローチャートを描くのではなく、主にプロンプトとツールの集合を用意します。基本的なエージェントはPythonの数行で書けます。モデルを選び、使えるツールを並べ、タスクを渡してエージェントを呼ぶだけです。SDKが、推論、ツール呼び出し、観察のループを、作業が終わるまで回します。

AWS専用ではありません。Amazon Bedrock、Anthropic、OpenAI、Ollamaなどのプロバイダーに対応し、任意のPython関数をツールにでき、MCPサーバーやAgent2Agentプロトコルとも連携します。大きな設計向けには、ツールとしてのエージェント、スワーム、グラフといった複数エージェントのパターンがあり、可観測性のためにOpenTelemetryのトレースを出力します。Python版と並んで、TypeScript版もあります。

StrandsはApache 2.0で無料です。AWSが自社のエージェント製品で使っており、Lambda、コンテナ、Bedrock AgentCoreに簡単にデプロイできます。最小限で読みやすいフレームワークを好み、すでにAWSを使っている開発者に向いています。明示的で決定的な制御フローが必要なチームには、グラフベースのツールのほうが合うかもしれません。
