---
title: vLLM
name: vLLM
subtitle: Motor de código aberto de alto desempenho para servir grandes modelos de linguagem, construído em torno do PagedAttention
slug: vllm
description: O vLLM é um motor de inferência e serviço de código aberto para modelos de linguagem. Agrupa requisições continuamente, gerencia a memória da GPU com PagedAttention, expõe uma API compatível com a OpenAI e roda em aceleradores da NVIDIA, AMD e outros.
website: https://vllm.ai
logo_url: ''
category: devtools
category_name: Ferramentas para desenvolvedores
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

O vLLM nasceu na UC Berkeley e virou uma das formas comuns de servir modelos abertos em produção. Sua ideia central, o PagedAttention, guarda o cache de atenção em blocos pequenos, como um sistema operacional pagina a memória, o que desperdiça bem menos memória de GPU do que abordagens anteriores. Combinado com o processamento em lote contínuo, que adiciona novas requisições a um lote em andamento em vez de esperar, atende muito mais usuários por GPU.

Na prática, você aponta para um modelo do Hugging Face, inicia um servidor e o chama por uma API compatível com a OpenAI, então o código de cliente existente funciona com poucas mudanças. Aceita modelos quantizados, paralelismo de tensores e de pipeline em muitas GPUs, decodificação especulativa, cache de prefixos e modelos multimodais e de mistura de especialistas, e novas famílias de modelos costumam ser suportadas rápido. O suporte a hardware vai além da NVIDIA, com GPUs da AMD, TPUs e outros aceleradores.

O vLLM é gratuito sob a licença Apache 2.0 e hospedado pela PyTorch Foundation, com contribuições de muitas empresas. Mira equipes que rodam a própria inferência, de uma única máquina com GPU a grandes clusters. É mais do que um entusiasta precisa para conversar com um modelo local, onde Ollama ou llama.cpp são mais simples, mas é o ponto de partida usual quando vazão e custo por token importam.
