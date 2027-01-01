---
title: Unsloth
name: Unsloth
subtitle: Biblioteca de código aberto que ajusta modelos de linguagem mais rápido e com muito menos memória de GPU
slug: unsloth
description: O Unsloth é um conjunto de ferramentas de código aberto para ajuste fino e aprendizado por reforço de modelos de linguagem. Kernels de GPU escritos à mão aceleram o treinamento e reduzem o uso de memória, de modo que modelos grandes podem ser ajustados em uma única GPU de consumo ou gratuita na nuvem.
website: https://unsloth.ai
logo_url: ''
category: devtools
category_name: Ferramentas para desenvolvedores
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

O Unsloth ataca um problema comum: o ajuste fino de um modelo exige mais memória de GPU do que a maioria das pessoas tem. O projeto reescreve como kernels otimizados as partes pesadas do treinamento, como a atenção e o passo reverso, e relata cerca de o dobro da velocidade com grande redução de memória sem alterar a precisão. Na prática, isso significa ajustar modelos na faixa de 7 a 70 bilhões de parâmetros em uma única GPU, ou nas GPUs gratuitas de serviços de notebooks.

Funciona com o ecossistema da Hugging Face e aceita modelos abertos populares das famílias Llama, Qwen, Gemma e DeepSeek, LoRA e ajuste fino completo, e os métodos de aprendizado por reforço usados em modelos de raciocínio. Notebooks prontos do Colab e do Kaggle percorrem as etapas, e os modelos podem ser exportados para GGUF para o llama.cpp e o Ollama ou salvos em formatos padrão. A equipe também publica versões quantizadas de modelos novos logo após o lançamento.

A biblioteca principal é gratuita e de código aberto, com níveis pagos para treinamento multi-GPU mais rápido e suporte empresarial. O Unsloth serve para desenvolvedores, pesquisadores e entusiastas que querem adaptar um modelo aos próprios dados sem alugar um cluster. Quem faz pré-treinamento em grande escala continuará usando frameworks mais pesados.
