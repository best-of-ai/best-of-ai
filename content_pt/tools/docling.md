---
title: Docling
name: Docling
subtitle: Conjunto de ferramentas de código aberto da IBM que converte PDFs, arquivos do Office e imagens em texto estruturado para IA
slug: docling
description: O Docling é um conjunto de ferramentas de conversão de documentos de código aberto que transforma PDF, Word, PowerPoint, HTML e imagens em Markdown ou JSON limpos. Usa análise de layout, reconhecimento de tabelas e OCR e se integra ao LangChain, ao LlamaIndex e a outros frameworks de IA.
website: https://docling-project.github.io/docling/
company: ibm
logo_url: ''
category: document-ai
category_name: Documentos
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

O Docling foi criado pela IBM Research para resolver um problema prático de quem constrói com modelos de linguagem: tirar texto utilizável de documentos reais. Lê PDFs, arquivos de Word e PowerPoint, planilhas, HTML e imagens, encontra a ordem de leitura, os títulos, as listas, as tabelas, as fórmulas e as figuras, e os exporta como Markdown, HTML ou em seu próprio formato JSON sem perdas. Seu modelo de tabelas recupera a estrutura de linhas e colunas, que a extração de texto simples costuma destruir.

Funciona localmente, sem enviar documento algum a um serviço, e processa PDFs com eficiência em um computador comum. Um OCR opcional cuida das páginas escaneadas, e um modelo compacto de visão e linguagem chamado Granite-Docling pode converter uma página inteira em uma só etapa. O Docling tem integrações prontas com LangChain, LlamaIndex e Haystack, uma ferramenta de linha de comando e um servidor MCP, e pode dividir documentos em trechos para recuperação.

O projeto é gratuito sob a licença MIT e agora é hospedado pela Linux Foundation, então não depende de um único fornecedor. Serve para desenvolvedores que constroem pipelines RAG, agentes sobre documentos de empresas ou preparação de conjuntos de dados e querem uma alternativa aberta e privada às APIs de documentos pagas. Digitalizações muito bagunçadas e layouts incomuns ainda precisam de conferência manual.
