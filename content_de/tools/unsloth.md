---
title: Unsloth
name: Unsloth
subtitle: Quelloffene Bibliothek, die Sprachmodelle schneller und mit weit weniger GPU-Speicher feinabstimmt
slug: unsloth
description: Unsloth ist ein quelloffenes Toolkit für Fine-Tuning und Reinforcement Learning von Sprachmodellen. Handgeschriebene GPU-Kernels beschleunigen das Training und senken den Speicherverbrauch, sodass große Modelle auf einer einzelnen Consumer-GPU oder kostenlosen Cloud-GPU angepasst werden können.
website: https://unsloth.ai
logo_url: ''
category: devtools
category_name: Entwicklertools
price: Freemium
featured: false
rank: 7
alternatives:
- together-ai
- fireworks-ai
- amazon-sagemaker
- vertex-ai
- replicate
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
- free_tier
- cloud_based
- nlp
- training
- model_based
i18n_source: 'ed21d7bdfc56'
---

Unsloth greift ein häufiges Problem auf: Fine-Tuning braucht mehr GPU-Speicher, als die meisten haben. Das Projekt schreibt die schweren Teile des Trainings, etwa Attention und den Rückwärtsdurchlauf, als optimierte Kernels neu und berichtet von etwa doppelter Geschwindigkeit bei stark reduziertem Speicher, ohne die Genauigkeit zu verändern. In der Praxis heißt das, dass du Modelle im Bereich von 7 bis 70 Milliarden Parametern auf einer einzelnen GPU oder auf den kostenlosen GPUs von Notebook-Diensten anpassen kannst.

Es arbeitet mit dem Hugging-Face-Ökosystem zusammen und unterstützt beliebte offene Modelle der Familien Llama, Qwen, Gemma und DeepSeek, LoRA und vollständiges Fine-Tuning sowie die Reinforcement-Learning-Methoden, die für Reasoning-Modelle verwendet werden. Fertige Colab- und Kaggle-Notebooks führen durch die Schritte, und Modelle lassen sich für llama.cpp und Ollama nach GGUF exportieren oder in Standardformaten speichern. Das Team veröffentlicht außerdem kurz nach dem Erscheinen neuer Modelle quantisierte Versionen.

Die Kernbibliothek ist kostenlos und quelloffen, mit Bezahlstufen für schnelleres Multi-GPU-Training und Enterprise-Support. Unsloth passt zu Entwicklern, Forschenden und Hobbyisten, die ein Modell an eigene Daten anpassen wollen, ohne einen Cluster zu mieten. Wer Pretraining im großen Maßstab macht, wird weiterhin schwerere Frameworks nutzen.
