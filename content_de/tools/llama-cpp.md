---
title: llama.cpp
name: llama.cpp
subtitle: C/C++-Inferenzmaschine, die große Sprachmodelle auf Laptops, Smartphones und Servern mit wenig Einrichtung ausführt
slug: llama-cpp
description: llama.cpp ist eine Open-Source-Engine, um Sprachmodelle lokal auszuführen. Sie nutzt das kompakte GGUF-Format und Quantisierung, damit große Modelle in wenig Speicher passen, läuft auf CPUs und den meisten GPUs und enthält einen OpenAI-kompatiblen Server.
website: https://github.com/ggml-org/llama.cpp
logo_url: ''
category: devtools
category_name: Entwicklertools
price: Free
featured: false
rank: 9
alternatives:
- ollama
- lm-studio
- jan-ai
- gpt4all
- openvino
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
i18n_source: '4ca14b2ad73b'
---

llama.cpp ist das Projekt, das es praktikabel gemacht hat, ein Sprachmodell auf einem gewöhnlichen Rechner auszuführen. Geschrieben in schlichtem C und C++ mit wenigen Abhängigkeiten, lädt es Modelle im GGUF-Format und führt sie auf einer CPU, auf Apple Silicon über Metal und auf GPUs von NVIDIA, AMD, über Vulkan und weitere Back-Ends aus. Aggressive Quantisierung bis auf wenige Bit pro Gewicht verkleinert den Speicherbedarf eines Modells, sodass ein Laptop oder Smartphone Modelle ausführen kann, die früher eine Rechenzentrumskarte brauchten.

Neben der Bibliothek gehören Kommandozeilenwerkzeuge zum Chatten, Benchmarken und Konvertieren von Modellen dazu sowie llama-server, ein schlanker Server mit OpenAI-kompatibler API und einfacher Weboberfläche. Es unterstützt das Aufteilen eines Modells zwischen GPU- und CPU-Speicher, grammatikbeschränkte Ausgabe, spekulatives Decoding und multimodale Modelle, und neue Architekturen erscheinen darin meist binnen weniger Tage nach der Veröffentlichung.

Viele beliebte lokale Werkzeuge bauen darauf auf. Ollama, LM Studio und Jan nutzen für die Inferenz llama.cpp oder die zugrunde liegende Bibliothek ggml, wer es direkt verwendet, bekommt also dieselbe Engine ohne Hülle. Es ist kostenlos und quelloffen und die richtige Wahl, wenn du Kontrolle über Optionen, Builds und Leistung willst. Es ist weniger bequem als eine fertige App, denn du baust oder lädst Binärdateien und verwaltest die Modelldateien selbst.
