---
title: SGLang
name: SGLang
subtitle: Schnelles quelloffenes Serving-Framework für Sprachmodelle mit Prefix-Caching und strukturierter Ausgabe
slug: sglang
description: SGLang ist ein quelloffenes Serving-Framework und eine Programmierschnittstelle für Sprach- und multimodale Modelle. Seine RadixAttention verwendet zwischengespeicherte Präfixe über Anfragen hinweg wieder, es verarbeitet strukturierte Ausgabe effizient und skaliert über viele GPUs.
website: https://github.com/sgl-project/sglang
logo_url: ''
category: devtools
category_name: Entwicklertools
price: Free
featured: false
rank: 6
alternatives:
- bentoml
- nvidia-nim
- ray
- baseten
- together-ai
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
- multimodal
- model_based
- fast
- community_driven
i18n_source: '872ecd544424'
---

SGLang begann bei LMSYS und der UC Berkeley als schnelle Laufzeitumgebung und zugleich als Sprache zum Schreiben von Programmen, die Modelle mehrfach aufrufen. Die Laufzeitumgebung ist der Teil, den die meisten nutzen. Seine RadixAttention hält den Cache gemeinsamer Prompt-Präfixe in einem Baum, sodass Anfragen, die mit demselben Systemprompt, denselben Few-Shot-Beispielen oder demselben Gesprächsverlauf beginnen, bereits erledigte Arbeit überspringen. Das hilft stark bei Chat, Agentenschleifen und Retrieval-Pipelines, in denen sich Prompts wiederholen.

Es bringt außerdem eingebaute Unterstützung für eingeschränktes Decoding mit, sodass sich die Ausgabe ohne große Verlangsamung auf ein JSON-Schema oder eine Grammatik festlegen lässt, dazu Continuous Batching, spekulatives Decoding, Quantisierung und Parallelität über viele GPUs. Für sehr große Mixture-of-Experts-Modelle unterstützt es Expertenparallelität und das Trennen der Prefill- und Decode-Phase auf verschiedene Maschinen. Es stellt einen OpenAI-kompatiblen Server bereit, sodass der meiste Client-Code unverändert läuft.

SGLang ist kostenlos und quelloffen und wird von mehreren KI-Laboren und Cloud-Anbietern produktiv eingesetzt, oft als Alternative zu vLLM. Welches schneller ist, hängt von Modell und Last ab, deshalb messen Teams meist beide. Es passt zu Ingenieuren, die ihre eigene Inferenz betreiben und den Durchsatz oder eine zuverlässige strukturierte Ausgabe maximal ausreizen müssen.
