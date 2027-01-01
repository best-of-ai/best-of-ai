---
title: 'Docling'
name: 'Docling'
subtitle: 'Open-source toolkit from IBM that converts PDFs, Office files and images into structured text for AI'
slug: 'docling'
description: 'Docling is an open-source document conversion toolkit that turns PDFs, Word, PowerPoint, HTML and images into clean Markdown or JSON. It uses layout analysis, table recognition and OCR, and plugs into LangChain, LlamaIndex and other AI frameworks.'
website: 'https://docling-project.github.io/docling/'
company: 'ibm'
logo_url: ''
category: 'document-ai'
category_name: 'Document AI'
price: 'Free'
featured: false
rank: 7
alternatives:
  - unstructured
  - reducto
  - abbyy
  - amazon-textract
  - azure-ai-document-intelligence
date: '2026-12-31'
tags: [document_ai, pdf, productivity, extraction, documents, ocr, summarization, document_processing, parsing, open_source, machine_learning, image_based, community_driven]
---

Docling was created by IBM Research to solve a practical problem for anyone building with language models: getting usable text out of real documents. It reads PDFs, Word and PowerPoint files, spreadsheets, HTML and images, finds the reading order, headings, lists, tables, formulas and figures, and exports them as Markdown, HTML or its own lossless JSON format. Its table model recovers row and column structure, which plain text extraction usually destroys.

It runs locally, with no document sent to a service, and processes PDFs efficiently on a normal computer. Optional OCR handles scanned pages, and a compact vision-language model called Granite-Docling can convert a whole page in one step. Docling has ready integrations with LangChain, LlamaIndex and Haystack, a command-line tool and an MCP server, and it can chunk documents for retrieval.

The project is free under the MIT license and is now hosted by the Linux Foundation, so it is not tied to one vendor. It suits developers building RAG pipelines, agents over company documents or dataset preparation, who want an open and private alternative to paid document APIs. Very messy scans and unusual layouts still need checking by hand.
