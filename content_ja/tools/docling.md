---
title: Docling
name: Docling
subtitle: PDF、Officeファイル、画像を、AI向けの構造化テキストに変換する、IBMのオープンソースのツールキット
slug: docling
description: Doclingは、PDF、Word、PowerPoint、HTML、画像を、きれいなMarkdownやJSONに変換する、オープンソースの文書変換ツールキットです。レイアウト解析、表の認識、OCRを使い、LangChainやLlamaIndexなどのAIフレームワークと連携します。
website: https://docling-project.github.io/docling/
company: ibm
logo_url: ''
category: document-ai
category_name: ドキュメントAI
price: Free
featured: false
rank: 7
alternatives:
- unstructured
- reducto
- abbyy
- amazon-textract
- azure-ai-document-intelligence
date: '2026-12-31'
tags:
- document_ai
- pdf
- productivity
- extraction
- documents
- ocr
- summarization
- document_processing
- parsing
- open_source
- machine_learning
- image_based
- community_driven
i18n_source: '0dc7d055fbfb'
---

Doclingは、言語モデルで開発する人が直面する現実的な問題、つまり実際の文書から使えるテキストを取り出すことを解決するために、IBM Researchが作りました。PDF、WordとPowerPointのファイル、スプレッドシート、HTML、画像を読み取り、読み順、見出し、リスト、表、数式、図を見つけて、Markdown、HTML、または独自のロスレスなJSON形式で出力します。表のモデルは行と列の構造を復元し、単純なテキスト抽出ではたいてい失われる情報を保ちます。

ローカルで動くので、文書をどこかのサービスに送る必要がなく、普通のコンピューターでもPDFを効率よく処理できます。スキャンされたページにはオプションのOCRが対応し、Granite-Doclingという小型の視覚言語モデルは、ページ全体を1段階で変換できます。LangChain、LlamaIndex、Haystackとの連携が用意され、コマンドラインツールとMCPサーバーもあり、検索向けに文書を分割することもできます。

プロジェクトはMITライセンスで無料で、現在はLinux Foundationがホストしているため、特定のベンダーに縛られません。RAGパイプライン、社内文書を扱うエージェント、データセットの準備を作っていて、有料の文書APIに代わるオープンでプライベートな選択肢がほしい開発者に向いています。とても雑なスキャンや珍しいレイアウトは、引き続き手作業での確認が必要です。
