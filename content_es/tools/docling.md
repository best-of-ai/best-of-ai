---
title: Docling
name: Docling
subtitle: Conjunto de herramientas de código abierto de IBM que convierte PDF, archivos de Office e imágenes en texto estructurado para IA
slug: docling
description: Docling es un conjunto de herramientas de conversión de documentos de código abierto que convierte PDF, Word, PowerPoint, HTML e imágenes en Markdown o JSON limpios. Usa análisis de maquetación, reconocimiento de tablas y OCR, y se integra con LangChain, LlamaIndex y otros frameworks de IA.
website: https://docling-project.github.io/docling/
company: ibm
logo_url: ''
category: document-ai
category_name: IA para documentos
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

Docling lo creó IBM Research para resolver un problema práctico de quien construye con modelos de lenguaje: sacar texto utilizable de documentos reales. Lee PDF, archivos de Word y PowerPoint, hojas de cálculo, HTML e imágenes, encuentra el orden de lectura, los títulos, las listas, las tablas, las fórmulas y las figuras, y los exporta como Markdown, HTML o su propio formato JSON sin pérdidas. Su modelo de tablas recupera la estructura de filas y columnas, que la extracción de texto simple suele destruir.

Funciona en local, sin enviar ningún documento a un servicio, y procesa PDF con eficiencia en un ordenador normal. Un OCR opcional se ocupa de las páginas escaneadas, y un modelo compacto de visión y lenguaje llamado Granite-Docling puede convertir una página entera en un solo paso. Docling tiene integraciones listas con LangChain, LlamaIndex y Haystack, una herramienta de línea de comandos y un servidor MCP, y puede fragmentar documentos para la recuperación.

El proyecto es gratuito con licencia MIT y ahora lo aloja la Linux Foundation, de modo que no depende de un solo proveedor. Va bien para desarrolladores que construyen canalizaciones RAG, agentes sobre documentos de empresa o preparación de conjuntos de datos y quieren una alternativa abierta y privada a las API de documentos de pago. Los escaneos muy desordenados y las maquetaciones poco comunes siguen necesitando revisión manual.
