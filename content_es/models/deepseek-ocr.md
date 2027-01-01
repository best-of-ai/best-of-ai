---
title: DeepSeek-OCR
name: DeepSeek-OCR
slug: deepseek-ocr
subtitle: El modelo abierto de 3B de DeepSeek que lee documentos comprimiendo las páginas en unos pocos tokens visuales
description: El modelo abierto de 3B de DeepSeek que lee documentos comprimiendo las páginas en unos pocos tokens visuales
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

DeepSeek-OCR es un modelo pequeño para convertir imágenes de páginas en texto y markdown estructurado. Su idea central es la compresión óptica: un codificador de visión empaqueta una página en muchos menos tokens que el texto que contiene, y un decodificador de mezcla de expertos de 3.000 millones de parámetros vuelve a leer el texto. DeepSeek informa de una precisión de decodificación de alrededor del 97 % con una compresión de unas diez veces, lo que apunta a una forma más barata de pasar documentos largos a los modelos de lenguaje. El código y los pesos están en GitHub y Hugging Face con licencia MIT y funcionan en una sola GPU.
