---
title: Axolotl
name: Axolotl
subtitle: Ferramenta de código aberto guiada por configuração para ajustar modelos de linguagem com muitos métodos e GPUs
slug: axolotl
description: O Axolotl é um framework de código aberto que ajusta modelos de linguagem a partir de um único arquivo de configuração YAML. Aceita ajuste fino completo, LoRA e QLoRA, ajuste por preferências e aprendizado por reforço, e escala de uma GPU para muitas.
website: https://axolotl.ai
logo_url: ''
category: devtools
category_name: Ferramentas para desenvolvedores
price: Free
featured: false
rank: 6
alternatives:
- together-ai
- amazon-sagemaker
- vertex-ai
- replicate
- weights-biases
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
- machine_learning
- nlp
- training
- model_based
- community_driven
i18n_source: '905007d444a8'
---

O Axolotl se baseia em uma ideia simples: descrever uma execução de treinamento em um arquivo YAML e deixar a ferramenta cuidar do resto. O arquivo indica o modelo base, os conjuntos de dados e seus formatos, o método e os hiperparâmetros, e o Axolotl cuida de tokenizar, empacotar as amostras, iniciar o trabalho e salvar o resultado. Isso facilita reproduzir, compartilhar e ajustar as execuções, e por isso é popular entre quem ajusta modelos com frequência.

Aceita uma ampla gama de métodos, incluindo ajuste fino completo, LoRA e QLoRA, métodos de otimização de preferências como DPO e aprendizado por reforço para modelos de raciocínio. Constrói sobre a pilha da Hugging Face e acrescenta treinamento com várias GPUs e vários nós com ferramentas como DeepSpeed e FSDP, contextos longos, quantização e muitas famílias de modelos abertos. As receitas da comunidade são um bom ponto de partida para modelos populares.

O Axolotl é gratuito e de código aberto. Exige mais conhecimento de configuração do que uma ferramenta baseada em notebooks como o Unsloth e, em troca, dá controle mais fino do treinamento. Serve para engenheiros de aprendizado de máquina e equipes pequenas que ajustam modelos abertos em GPUs alugadas ou em servidores próprios e querem uma configuração repetível em vez de scripts improvisados.
