---
title: 'vLLM'
name: 'vLLM'
subtitle: 'High-throughput open-source engine for serving large language models, built around PagedAttention'
slug: 'vllm'
description: 'vLLM is an open-source inference and serving engine for language models. It batches requests continuously, manages GPU memory with PagedAttention, exposes an OpenAI-compatible API and runs on NVIDIA, AMD and other accelerators.'
website: 'https://vllm.ai'
logo_url: ''
category: 'devtools'
category_name: 'DevTools'
price: 'Free'
featured: false
rank: 8
alternatives:
  - ollama
  - bentoml
  - nvidia-nim
  - ray
  - baseten
date: '2026-12-31'
tags: [developer_tools, code_generation, infrastructure, deployment, development, devops, ci_cd, cloud, api, open_source, api_available, nlp, model_based, community_driven]
---

vLLM began at UC Berkeley and became one of the standard ways to serve open models in production. Its central idea, PagedAttention, stores the attention cache in small blocks the way an operating system pages memory, which wastes far less GPU memory than older approaches. Combined with continuous batching, which adds new requests to a running batch instead of waiting, it serves many more users per GPU.

In practice you point it at a model from Hugging Face, start a server, and call it through an OpenAI-compatible API, so existing client code works with little change. It supports quantized models, tensor and pipeline parallelism across many GPUs, speculative decoding, prefix caching and multimodal and mixture-of-experts models, and new model families are usually supported quickly. Hardware support extends beyond NVIDIA to AMD GPUs, TPUs and other accelerators.

vLLM is free under the Apache 2.0 license and is hosted by the PyTorch Foundation, with contributions from many companies. It is aimed at teams running their own inference, from a single GPU box to large clusters. It is more than a hobbyist needs for chatting with a local model, where Ollama or llama.cpp is simpler, but it is the usual starting point when throughput and cost per token matter.
