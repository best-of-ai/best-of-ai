---
title: Docling
name: Docling
subtitle: Boîte à outils open source d'IBM qui convertit PDF, fichiers Office et images en texte structuré pour l'IA
slug: docling
description: Docling est une boîte à outils open source de conversion de documents qui transforme PDF, Word, PowerPoint, HTML et images en Markdown ou en JSON propres. Elle s'appuie sur l'analyse de mise en page, la reconnaissance de tableaux et l'OCR, et s'intègre à LangChain, LlamaIndex et d'autres frameworks d'IA.
website: https://docling-project.github.io/docling/
company: ibm
logo_url: ''
category: document-ai
category_name: IA pour documents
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

Docling a été créé par IBM Research pour résoudre un problème pratique de tous ceux qui construisent avec des modèles de langage : extraire un texte exploitable de vrais documents. Il lit les PDF, les fichiers Word et PowerPoint, les feuilles de calcul, le HTML et les images, repère l'ordre de lecture, les titres, les listes, les tableaux, les formules et les figures, et les exporte en Markdown, en HTML ou dans son propre format JSON sans perte. Son modèle de tableaux retrouve la structure en lignes et colonnes, que l'extraction de texte simple détruit en général.

Il s'exécute en local, sans qu'aucun document ne soit envoyé à un service, et traite efficacement les PDF sur un ordinateur ordinaire. Un OCR optionnel gère les pages numérisées, et un petit modèle vision-langage nommé Granite-Docling peut convertir une page entière en une seule étape. Docling dispose d'intégrations prêtes avec LangChain, LlamaIndex et Haystack, d'un outil en ligne de commande et d'un serveur MCP, et peut découper des documents pour la recherche.

Le projet est gratuit sous licence MIT et est désormais hébergé par la Linux Foundation, il n'est donc lié à aucun fournisseur. Il convient aux développeurs qui construisent des pipelines RAG, des agents sur des documents d'entreprise ou préparent des jeux de données, et qui veulent une alternative ouverte et privée aux API de documents payantes. Les numérisations très désordonnées et les mises en page inhabituelles demandent encore une vérification manuelle.
