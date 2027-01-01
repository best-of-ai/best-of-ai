---
title: 'llama.cpp'
name: 'llama.cpp'
subtitle: 'C/C++ inference engine that runs large language models on laptops, phones and servers with little setup'
slug: 'llama-cpp'
description: 'llama.cpp is an open-source engine for running language models locally. It uses the compact GGUF format and quantization to fit large models into modest memory, runs on CPUs and most GPUs, and includes an OpenAI-compatible server.'
website: 'https://github.com/ggml-org/llama.cpp'
logo_url: ''
category: 'devtools'
category_name: 'DevTools'
price: 'Free'
featured: false
rank: 9
alternatives:
  - ollama
  - lm-studio
  - jan-ai
  - gpt4all
  - openvino
date: '2026-12-31'
tags: [developer_tools, code_generation, infrastructure, deployment, development, devops, ci_cd, cloud, api, open_source, nlp, model_based, community_driven]
---

llama.cpp is the project that made running a language model on an ordinary computer practical. Written in plain C and C++ with few dependencies, it loads models in the GGUF format and runs them on a CPU, on Apple Silicon through Metal, and on NVIDIA, AMD, Vulkan and other GPU back ends. Aggressive quantization, down to a few bits per weight, shrinks the memory a model needs, which lets a laptop or a phone run models that once needed a data center card.

Beyond the library, it ships command-line tools for chatting, benchmarking and converting models, and llama-server, a lightweight server that exposes an OpenAI-compatible API and a basic web interface. It supports splitting a model between GPU and CPU memory, grammar-constrained output, speculative decoding and multimodal models, and new architectures usually appear in it within days of release.

Many popular local tools are built on it. Ollama, LM Studio and Jan all use llama.cpp or its underlying ggml library for inference, so using it directly gives you the same engine without the wrapper. It is free and open source, and it is the right choice when you want control over flags, builds and performance. It is less friendly than a packaged app, since you compile or download binaries and manage model files yourself.
