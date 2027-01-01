---
title: 'DeepSeek-OCR'
name: 'DeepSeek-OCR'
slug: 'deepseek-ocr'
subtitle: 'DeepSeek''s 3B open model that reads documents by compressing pages into a few vision tokens'
description: 'DeepSeek''s 3B open model that reads documents by compressing pages into a few vision tokens'
company: 'deepseek'
model_type: 'Multimodal'
logo_url: ''
product_url: 'https://github.com/deepseek-ai/DeepSeek-OCR'
price: 'Free'
rank: 5
release_date: '2025-10-20'
param_count: '3B'
modality: [text, image]
open_weight: true
license: 'MIT'
api_available: false
access_methods: [Self-hosted]
runs_at_home: true
platforms: ['Hugging Face', GitHub]
date: '2026-12-31'
tags: [ocr, document-understanding, open-weight, vision, compression]
---

DeepSeek-OCR is a small model for turning page images into text and structured markdown. Its main idea is optical compression: a vision encoder packs a page into far fewer tokens than the text it holds, and a 3 billion parameter mixture-of-experts decoder reads the text back out. DeepSeek reports about 97 percent decoding precision at roughly ten times compression, which points to a cheaper way to feed long documents to language models. The code and weights are on GitHub and Hugging Face under the MIT license and run on a single GPU.
