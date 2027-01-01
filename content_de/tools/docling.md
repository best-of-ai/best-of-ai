---
title: Docling
name: Docling
subtitle: Open-Source-Toolkit von IBM, das PDFs, Office-Dateien und Bilder in strukturierten Text für KI umwandelt
slug: docling
description: Docling ist ein quelloffenes Toolkit zur Dokumentenkonvertierung, das PDF, Word, PowerPoint, HTML und Bilder in sauberes Markdown oder JSON umwandelt. Es nutzt Layoutanalyse, Tabellenerkennung und OCR und lässt sich in LangChain, LlamaIndex und andere KI-Frameworks einbinden.
website: https://docling-project.github.io/docling/
company: ibm
logo_url: ''
category: document-ai
category_name: Dokument-KI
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

Docling wurde von IBM Research entwickelt, um ein praktisches Problem aller zu lösen, die mit Sprachmodellen arbeiten: brauchbaren Text aus echten Dokumenten zu holen. Es liest PDFs, Word- und PowerPoint-Dateien, Tabellen, HTML und Bilder, erkennt Leserichtung, Überschriften, Listen, Tabellen, Formeln und Abbildungen und exportiert sie als Markdown, HTML oder in seinem eigenen verlustfreien JSON-Format. Sein Tabellenmodell stellt die Zeilen- und Spaltenstruktur wieder her, die einfache Textextraktion meist zerstört.

Es läuft lokal, ohne dass ein Dokument an einen Dienst gesendet wird, und verarbeitet PDFs auf einem normalen Computer effizient. Eine optionale OCR übernimmt gescannte Seiten, und ein kompaktes Vision-Sprach-Modell namens Granite-Docling kann eine ganze Seite in einem Schritt konvertieren. Docling hat fertige Integrationen mit LangChain, LlamaIndex und Haystack, ein Kommandozeilenwerkzeug und einen MCP-Server und kann Dokumente für das Retrieval in Abschnitte teilen.

Das Projekt ist unter der MIT-Lizenz kostenlos und wird inzwischen von der Linux Foundation gehostet, ist also an keinen einzelnen Anbieter gebunden. Es passt zu Entwicklern, die RAG-Pipelines, Agenten über Firmendokumente oder die Aufbereitung von Datensätzen bauen und eine offene, private Alternative zu kostenpflichtigen Dokumenten-APIs wollen. Sehr unordentliche Scans und ungewöhnliche Layouts müssen weiterhin von Hand geprüft werden.
