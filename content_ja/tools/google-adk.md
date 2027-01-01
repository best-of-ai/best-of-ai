---
title: Agent Development Kit
name: Agent Development Kit
subtitle: AIエージェントの構築、テスト、デプロイに使える、Googleのコード中心のオープンソースのツールキット
slug: google-adk
description: Agent Development Kit（ADK）は、Python、Java、Go、TypeScriptでエージェントやマルチエージェントシステムを作るための、Googleのオープンソースのフレームワークです。GeminiとGoogle Cloud向けに調整されていますが、ほかのモデルでも動き、評価とデプロイのツールも含みます。
website: https://google.github.io/adk-docs/
company: google
logo_url: ''
category: ai-agents
category_name: AIエージェント
price: Free
featured: false
rank: 6
alternatives:
- langgraph
- crewai
- autogen-ai
- smolagents
- openai-agents-sdk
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
- cloud_based
- model_based
- community_driven
i18n_source: '38191e8a301d'
---

ADKは、Googleが自社のエージェント製品で内部的に使っているフレームワークを、オープンソースにしたものです。エージェントをコードで定義し、ツールを与え、順次や並列のパイプライン、ループ、互いに仕事を委任し合うエージェントのチームなどに組み合わせます。エージェントが普通のコードなので、バージョン管理、テスト、レビューが簡単で、ドラッグ＆ドロップのビルダーを好まないソフトウェアエンジニアに合います。

ローカルの開発者向けインターフェースでエージェントを実行して中身を確認でき、評価セットを定義してエージェントの動作を採点でき、セッションとメモリも組み込まれています。ツールにはMCP、ほかのフレームワークで作られたエージェントとの通信にはAgent2Agentプロトコルを使えます。デプロイ先にはCloud Run、コンテナ、Vertex AI Agent Engineがあり、Google Cloudではノートパソコンから本番までの距離が短くなります。

ADKはApache 2.0で無料です。Geminiモデルが標準ですが、LiteLLMなどのコネクターを通じて、ほかのモデルでも動きます。すでにGoogle CloudやGeminiを使っているチーム、評価が組み込まれたコード中心のフレームワークがほしい人に適した選択です。LangChainやLangGraphより新しいため、サードパーティのエコシステムは小さめです。
