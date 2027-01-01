---
title: TensorRT-LLM
name: TensorRT-LLM
subtitle: A biblioteca de código aberto da NVIDIA para inferência rápida de grandes modelos de linguagem em GPUs da NVIDIA
slug: tensorrt-llm
description: O TensorRT-LLM é a biblioteca de código aberto da NVIDIA para otimizar e rodar grandes modelos de linguagem em GPUs da NVIDIA. Oferece kernels ajustados, quantização para formatos de baixa precisão, processamento em lote em andamento e paralelismo multi-GPU, e fica por baixo dos produtos de inferência da NVIDIA.
website: https://github.com/NVIDIA/TensorRT-LLM
company: nvidia
logo_url: ''
category: devtools
category_name: Ferramentas para desenvolvedores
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

O TensorRT-LLM é onde a NVIDIA reúne suas otimizações de inferência para modelos de linguagem. Traz uma API em Python para definir e construir modelos, além de kernels de atenção muito ajustados, cache de chave-valor paginado, processamento em lote em andamento, decodificação especulativa e suporte a formatos de baixa precisão como FP8 e FP4 nas GPUs recentes. O objetivo é obter o máximo de tokens por segundo e o menor custo por token em hardware da NVIDIA.

Aceita paralelismo de tensores, de pipeline e de especialistas para rodar um único modelo em muitas GPUs e nós, o que importa para os maiores modelos de mistura de especialistas. É o motor por trás dos microsserviços NVIDIA NIM e funciona com o Triton Inference Server e o framework de serviço Dynamo, além de poder ser usado por seu próprio servidor. Muitos modelos abertos populares têm configurações prontas.

A biblioteca é gratuita e de código aberto e roda apenas em GPUs da NVIDIA, o que é seu preço. Em comparação com o vLLM ou o SGLang, pode ser mais rápida em hardware da NVIDIA para modelos bem suportados, ao custo de uma configuração mais exigente e de maior acoplamento às ferramentas da NVIDIA. Serve para equipes padronizadas em NVIDIA que querem extrair o último ponto de desempenho de suas GPUs.
