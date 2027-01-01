---
title: DSPy
name: DSPy
subtitle: Stanfords quelloffenes Framework, um Sprachmodelle zu programmieren und Prompts automatisch zu optimieren
slug: dspy
description: DSPy ist ein quelloffenes Framework von Stanford NLP zum Bauen von Programmen mit Sprachmodellen. Du deklarierst, was jeder Schritt tun soll, als typisierte Signatur und setzt Module zusammen, dann stimmt ein Optimierer Prompts, Beispiele oder Gewichte anhand einer von dir definierten Metrik ab.
website: https://dspy.ai
logo_url: ''
category: devtools
category_name: Entwicklertools
price: Free
featured: false
rank: 6
alternatives:
- langchain
- llamaindex
- haystack
- promptfoo
- humanloop
date: '2026-12-31'
tags:
- developer_tools
- code_generation
- infrastructure
- deployment
- development
- devops
- ci_cd
- cloud
- api
- open_source
- nlp
- model_based
- community_driven
i18n_source: '8383b5d23c36'
---

DSPy geht von der Klage aus, dass handgeschriebene Prompts brüchig sind: Wechselt man Modell oder Daten, funktioniert der Prompt nicht mehr. Statt Prompt-Text zu schreiben, schreibst du eine Signatur, die sagt, was hineingeht und was herauskommt, etwa eine Frage und eine kurze Antwort, und wählst ein Modul wie Predict, ChainOfThought oder ReAct. Das Framework macht daraus Prompts für das jeweils verwendete Modell, sodass dasselbe Programm auf verschiedenen Modellen laufen kann.

Das Besondere ist die Optimierung. Du lieferst einige Beispiele und eine Metrik, die Ausgaben bewertet, und ein Optimierer wie MIPROv2 oder GEPA sucht bessere Anweisungen und Few-Shot-Beispiele oder stimmt Gewichte ab, um den Wert zu erhöhen. So lassen sich Pipelines wie Retrieval-Augmented Generation, Klassifikation und Agentenschleifen systematischer verbessern, und ein Modellwechsel wird zu einer Neuoptimierung statt zu einer Neufassung.

DSPy ist kostenlos und quelloffen unter der MIT-Lizenz und arbeitet über LiteLLM mit den meisten Modellanbietern. Es belohnt Leute, die gern in Metriken und Evaluierungssätzen denken, und hat eine steilere Lernkurve als der direkte Aufruf eines Modells. Teams mit messbaren Aufgaben und etwas gelabelten Daten profitieren am meisten.
