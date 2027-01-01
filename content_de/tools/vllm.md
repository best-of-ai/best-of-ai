---
title: vLLM
name: vLLM
subtitle: Quelloffene Hochdurchsatz-Engine zum Bereitstellen großer Sprachmodelle, aufgebaut um PagedAttention
slug: vllm
description: vLLM ist eine quelloffene Inferenz- und Serving-Engine für Sprachmodelle. Sie bündelt Anfragen fortlaufend, verwaltet den GPU-Speicher mit PagedAttention, stellt eine OpenAI-kompatible API bereit und läuft auf Beschleunigern von NVIDIA, AMD und weiteren.
website: https://vllm.ai
logo_url: ''
category: devtools
category_name: Entwicklertools
price: Free
featured: false
rank: 8
alternatives:
- ollama
- bentoml
- nvidia-nim
- ray
- baseten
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
- api_available
- nlp
- model_based
- community_driven
i18n_source: '5e0dd51a1490'
---

vLLM entstand an der UC Berkeley und wurde zu einem der gängigen Wege, offene Modelle in Produktion bereitzustellen. Seine zentrale Idee, PagedAttention, legt den Attention-Cache in kleinen Blöcken ab, ähnlich wie ein Betriebssystem Speicher in Seiten verwaltet, und verschwendet damit deutlich weniger GPU-Speicher als ältere Ansätze. Zusammen mit Continuous Batching, das neue Anfragen einem laufenden Batch hinzufügt, statt zu warten, bedient es pro GPU viel mehr Nutzer.

In der Praxis richtest du es auf ein Modell von Hugging Face, startest einen Server und rufst ihn über eine OpenAI-kompatible API auf, sodass vorhandener Client-Code mit wenigen Änderungen funktioniert. Es unterstützt quantisierte Modelle, Tensor- und Pipeline-Parallelität über viele GPUs, spekulatives Decoding, Prefix-Caching sowie multimodale und Mixture-of-Experts-Modelle, und neue Modellfamilien werden meist schnell unterstützt. Die Hardware-Unterstützung reicht über NVIDIA hinaus zu AMD-GPUs, TPUs und anderen Beschleunigern.

vLLM ist unter der Apache-2.0-Lizenz kostenlos und wird von der PyTorch Foundation gehostet, mit Beiträgen vieler Unternehmen. Es richtet sich an Teams, die ihre eigene Inferenz betreiben, von einem einzelnen GPU-Rechner bis zu großen Clustern. Für den Hobby-Chat mit einem lokalen Modell ist es mehr als nötig, dort sind Ollama oder llama.cpp einfacher, aber es ist der übliche Ausgangspunkt, wenn Durchsatz und Kosten pro Token zählen.
