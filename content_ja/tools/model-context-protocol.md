---
title: Model Context Protocol
name: Model Context Protocol
subtitle: 共通のインターフェースで、AIアプリケーションをツール、データ、プロンプトにつなぐ、オープンな標準
slug: model-context-protocol
description: Model Context Protocol（MCP）は、AIアプリケーションを外部のツールやデータソースにつなぐための、オープンな標準です。サーバーがツール、リソース、プロンプトを公開し、アシスタントやIDEなど、対応するクライアントなら、個別の連携コードなしで使えます。
website: https://modelcontextprotocol.io
company: anthropic
logo_url: ''
category: devtools
category_name: 開発者向け
price: Free
featured: false
rank: 9
alternatives:
- composio-ai
- zapier-mcp
- langchain
- llamaindex
- e2b-ai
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
- customizable
- integrations
- model_based
i18n_source: '07c0de86da85'
---

MCPは、AIアプリケーションが、ツールごとに専用のコネクターを必要とするという、繰り返される問題へのAnthropicの答えとして生まれました。プロトコルは、チャットアシスタントやコードエディターのようなクライアントが、機能を提供するサーバーと話すための共通の方法を定めます。サーバーは、モデルが呼び出せるツール、読み取れるリソース、再利用できるプロンプトテンプレートを公開でき、すべてJSON-RPC上の標準の形式で記述されます。

インターフェースが共通なので、1つのサーバーが多くのクライアントで動き、1つのクライアントが何千ものサーバーを使えます。データベース、ファイルシステム、GitHub、Slack、ブラウザー、クラウドプラットフォーム、数え切れないほどの業務アプリ用のサーバーがあり、Python、TypeScript、Java、C#、Goなどの公式SDKがあります。リモートのサーバーはOAuthに基づく認可つきのHTTPを使うため、ローカルで動かす代わりに、ベンダーがホストできます。

MCPはオープンで無料で、現在はLinux FoundationのAgentic AI Foundationのもとで運営され、Anthropic、OpenAI、Google、Microsoftなど多くの企業が支持しています。うまく使うには注意が必要です。接続したツールは、プライベートなデータを読んだり、操作を実行したりできるため、権限、サーバーへの信頼、プロンプトインジェクションへの対策が重要になります。エージェントに外部の世界へのアクセスを与える標準的な方法に、ますますなりつつあります。
