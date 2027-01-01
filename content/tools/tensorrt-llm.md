---
title: 'TensorRT-LLM'
name: 'TensorRT-LLM'
subtitle: 'NVIDIA''s open-source library for fast large language model inference on NVIDIA GPUs'
slug: 'tensorrt-llm'
description: 'TensorRT-LLM is NVIDIA''s open-source library for optimizing and running large language models on NVIDIA GPUs. It provides tuned kernels, quantization to low-precision formats, in-flight batching and multi-GPU parallelism, and it sits underneath NVIDIA''s inference products.'
website: 'https://github.com/NVIDIA/TensorRT-LLM'
company: 'nvidia'
logo_url: ''
category: 'devtools'
category_name: 'DevTools'
price: 'Free'
featured: false
rank: 6
alternatives:
  - nvidia-nim
  - bentoml
  - ray
  - baseten
  - nvidia-cuda
date: '2026-12-31'
tags: [developer_tools, code_generation, infrastructure, deployment, development, devops, ci_cd, cloud, api, open_source, nlp, model_based, community_driven]
---

TensorRT-LLM is where NVIDIA puts its inference optimizations for language models. It supplies a Python API to define and build models, plus highly tuned attention kernels, paged key-value caching, in-flight batching, speculative decoding and support for low-precision formats such as FP8 and FP4 on recent GPUs. The goal is the most tokens per second and the lowest cost per token on NVIDIA hardware.

It supports tensor, pipeline and expert parallelism for running a single model across many GPUs and nodes, which matters for the largest mixture-of-experts models. It is the engine behind NVIDIA NIM microservices and works with the Triton Inference Server and the Dynamo serving framework, and it can also be used through its own server. Many popular open models have ready-made configurations.

The library is free and open source and runs only on NVIDIA GPUs, which is its trade-off. Compared with vLLM or SGLang, it can be faster on NVIDIA hardware for well-supported models, at the cost of a steeper setup and tighter coupling to NVIDIA tooling. It suits teams that have standardized on NVIDIA and want the last bit of performance from their GPUs.
