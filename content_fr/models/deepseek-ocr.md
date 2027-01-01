---
title: DeepSeek-OCR
name: DeepSeek-OCR
slug: deepseek-ocr
subtitle: Le modèle ouvert de 3 Md de paramètres de DeepSeek, qui lit les documents en compressant les pages en quelques tokens visuels
description: Le modèle ouvert de 3 Md de paramètres de DeepSeek, qui lit les documents en compressant les pages en quelques tokens visuels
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

DeepSeek-OCR est un petit modèle qui transforme des images de pages en texte et en markdown structuré. Son idée centrale est la compression optique : un encodeur de vision condense une page en beaucoup moins de tokens que le texte qu'elle contient, puis un décodeur en mélange d'experts de 3 milliards de paramètres relit le texte. DeepSeek annonce environ 97 % de précision de décodage pour une compression d'à peu près dix fois, ce qui laisse entrevoir une façon moins coûteuse de fournir de longs documents aux modèles de langage. Le code et les poids sont sur GitHub et Hugging Face sous licence MIT et tournent sur un seul GPU.
