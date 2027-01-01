---
title: TensorRT-LLM
name: TensorRT-LLM
subtitle: NVIDIAs quelloffene Bibliothek für schnelle Inferenz großer Sprachmodelle auf NVIDIA-GPUs
slug: tensorrt-llm
description: TensorRT-LLM ist NVIDIAs quelloffene Bibliothek zum Optimieren und Ausführen großer Sprachmodelle auf NVIDIA-GPUs. Sie liefert abgestimmte Kernels, Quantisierung auf Formate mit niedriger Genauigkeit, In-Flight-Batching und Multi-GPU-Parallelität und bildet die Grundlage der Inferenzprodukte von NVIDIA.
website: https://github.com/NVIDIA/TensorRT-LLM
company: nvidia
logo_url: ''
category: devtools
category_name: Entwicklertools
price: Free
featured: false
rank: 6
alternatives:
- nvidia-nim
- bentoml
- ray
- baseten
- nvidia-cuda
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
i18n_source: 'b05344cdfad4'
---

TensorRT-LLM ist der Ort, an dem NVIDIA seine Inferenzoptimierungen für Sprachmodelle bündelt. Es liefert eine Python-API zum Definieren und Bauen von Modellen sowie stark abgestimmte Attention-Kernels, einen seitenweise verwalteten Key-Value-Cache, In-Flight-Batching, spekulatives Decoding und Unterstützung für Formate mit niedriger Genauigkeit wie FP8 und FP4 auf aktuellen GPUs. Das Ziel sind möglichst viele Tokens pro Sekunde und möglichst niedrige Kosten pro Token auf NVIDIA-Hardware.

Es unterstützt Tensor-, Pipeline- und Expertenparallelität, um ein einzelnes Modell über viele GPUs und Knoten auszuführen, was für die größten Mixture-of-Experts-Modelle wichtig ist. Es ist der Motor hinter den NVIDIA-NIM-Microservices, arbeitet mit dem Triton Inference Server und dem Serving-Framework Dynamo zusammen und lässt sich auch über einen eigenen Server nutzen. Für viele beliebte offene Modelle gibt es fertige Konfigurationen.

Die Bibliothek ist kostenlos und quelloffen und läuft nur auf NVIDIA-GPUs, was ihr Kompromiss ist. Im Vergleich zu vLLM oder SGLang kann sie auf NVIDIA-Hardware bei gut unterstützten Modellen schneller sein, zum Preis einer aufwendigeren Einrichtung und engerer Bindung an NVIDIA-Werkzeuge. Sie passt zu Teams, die auf NVIDIA standardisiert haben und das letzte Quäntchen Leistung aus ihren GPUs holen wollen.
