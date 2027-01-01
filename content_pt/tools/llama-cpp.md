---
title: llama.cpp
name: llama.cpp
subtitle: Motor de inferência em C/C++ que roda grandes modelos de linguagem em notebooks, celulares e servidores com pouca configuração
slug: llama-cpp
description: O llama.cpp é um motor de código aberto para rodar modelos de linguagem localmente. Usa o formato compacto GGUF e a quantização para que modelos grandes caibam em pouca memória, funciona em CPUs e na maioria das GPUs e inclui um servidor compatível com a OpenAI.
website: https://github.com/ggml-org/llama.cpp
logo_url: ''
category: devtools
category_name: Ferramentas para desenvolvedores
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

O llama.cpp é o projeto que tornou prático rodar um modelo de linguagem em um computador comum. Escrito em C e C++ puros e com poucas dependências, carrega modelos no formato GGUF e os executa em uma CPU, em Apple Silicon por meio do Metal e em GPUs da NVIDIA, AMD, Vulkan e outros back ends. A quantização agressiva, de até poucos bits por peso, reduz a memória de que um modelo precisa, o que permite que um notebook ou celular rode modelos que antes exigiam uma placa de data center.

Além da biblioteca, traz ferramentas de linha de comando para conversar, medir desempenho e converter modelos, e o llama-server, um servidor leve que expõe uma API compatível com a OpenAI e uma interface web básica. Aceita dividir um modelo entre a memória da GPU e da CPU, saída restringida por gramática, decodificação especulativa e modelos multimodais, e arquiteturas novas costumam aparecer nele em poucos dias após o lançamento.

Muitas ferramentas locais populares são construídas sobre ele. Ollama, LM Studio e Jan usam o llama.cpp ou sua biblioteca ggml subjacente para a inferência, então usá-lo diretamente dá o mesmo motor sem o invólucro. É gratuito e de código aberto, e é a escolha certa quando você quer controle sobre opções, compilações e desempenho. É menos amigável que um app empacotado, já que você compila ou baixa binários e gerencia os arquivos dos modelos por conta própria.
