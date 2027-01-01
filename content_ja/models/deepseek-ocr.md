---
title: DeepSeek-OCR
name: DeepSeek-OCR
slug: deepseek-ocr
subtitle: ページを少数のビジョントークンに圧縮して文書を読む、DeepSeekの30億パラメータのオープンモデル
description: ページを少数のビジョントークンに圧縮して文書を読む、DeepSeekの30億パラメータのオープンモデル
company: deepseek
model_type: Multimodal
logo_url: ''
product_url: https://github.com/deepseek-ai/DeepSeek-OCR
price: Free
rank: 5
release_date: '2025-10-20'
param_count: 3B
modality:
- text
- image
open_weight: true
license: MIT
api_available: false
access_methods:
- Self-hosted
runs_at_home: true
platforms:
- Hugging Face
- GitHub
date: '2026-12-31'
tags:
- ocr
- document-understanding
- open-weight
- vision
- compression
i18n_source: 'd8eaa14c9adf'
---

DeepSeek-OCRは、ページ画像をテキストや構造化されたMarkdownに変換する小型モデルです。核になるのは光学圧縮という考え方で、ビジョンエンコーダがページを、そこに含まれるテキストよりずっと少ないトークンにまとめ、パラメータ数30億のMixture of Expertsデコーダがテキストを読み出します。DeepSeekは約10倍の圧縮で約97%のデコード精度を報告しており、長い文書を言語モデルに安く渡す方法として注目されます。コードと重みはMITライセンスでGitHubとHugging Faceにあり、GPU 1枚で動きます。
