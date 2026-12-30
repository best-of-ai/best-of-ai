---
title: OpenQodex
name: OpenQodex
subtitle: 自分のモデルで、ローカルでもGitHubでも使えるオープンソースのAIコードレビュー
slug: openqodex
description: OpenQodexは、プッシュする前、Claude CodeやCodexの中、あるいはプルリクエストへのインラインコメントとして動く、オープンソースのAIコードレビュアーです。モデルのサブスクリプションやキーは自分のものを使い、22の内蔵スキャナーがまずAIなしで走ります。
website: https://openqodex.com
logo_url: ''
category: code-assistant
category_name: コードアシスタント
price: Freemium
featured: false
rank: 5
alternatives:
- coderabbit-ai
- greptile
- qodo-ai
- codacy
- graphite
- sourcegraph-cody
date: '2026-12-20'
tags:
- code_generation
- developer_tools
- productivity
- coding
- programming
- autocomplete
- debugging
- refactoring
- ide
- open_source
- model_based
- community_driven
i18n_source: 'c09394f6ac83'
---

npx openqodex initでインストールし、エージェントに変更のレビューを頼みます。セッションの記憶を持たない新しいレビュアーのプロセスがdiffを読むので、コードを書いたエージェントとは別の、第二の意見になります。22のスキャナーは、モデルを使う前に、シークレット、セキュリティ、依存関係、lintを調べ、指摘は変更した行に付きます。あるレビュアーが利用上限に達すると、リストの次のレビュアーが引き継ぎます。

ホスト版はGitHub Appで、プルリクエストにインラインコメントを付け、GitHub、GitLab、Bitbucket、その他のGitホストで動きます。OpenQodexは、オープンソースの50のプルリクエストによる公開ベンチマークでバグの63.1%を見つけ、CodeRabbitの59.5%、Greptileの44.9%を上回ったとしています。これはプロジェクト自身の測定値です。

ローカルでの実行は無料でオープンソースで、ホスト版のプルリクエストレビューはチームで月99ドルです。すでに払っているAIのサブスクリプションを再利用できる、CodeRabbitやGreptileの代替という位置づけです。
