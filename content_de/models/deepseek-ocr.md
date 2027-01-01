---
title: DeepSeek-OCR
name: DeepSeek-OCR
slug: deepseek-ocr
subtitle: DeepSeeks offenes 3B-Modell, das Dokumente liest, indem es Seiten in wenige Vision-Tokens komprimiert
description: DeepSeeks offenes 3B-Modell, das Dokumente liest, indem es Seiten in wenige Vision-Tokens komprimiert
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

DeepSeek-OCR ist ein kleines Modell, das Seitenbilder in Text und strukturiertes Markdown umwandelt. Die Kernidee ist optische Kompression: Ein Vision-Encoder packt eine Seite in deutlich weniger Tokens, als der enthaltene Text bräuchte, und ein Mixture-of-Experts-Decoder mit 3 Milliarden Parametern liest den Text wieder aus. DeepSeek berichtet von etwa 97 Prozent Decodiergenauigkeit bei rund zehnfacher Kompression, was auf einen günstigeren Weg hindeutet, lange Dokumente an Sprachmodelle zu übergeben. Code und Gewichte liegen unter MIT-Lizenz auf GitHub und Hugging Face und laufen auf einer einzelnen GPU.
