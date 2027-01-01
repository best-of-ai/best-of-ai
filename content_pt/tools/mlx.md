---
title: MLX
name: MLX
subtitle: O framework de arrays de código aberto da Apple para aprendizado de máquina rápido em Apple silicon com memória unificada
slug: mlx
description: O MLX é um framework de arrays de código aberto da equipe de pesquisa em aprendizado de máquina da Apple, projetado para Apple silicon. Usa memória unificada para que os arrays fiquem em um só lugar para a CPU e a GPU, oferece APIs parecidas com NumPy e PyTorch e sustenta um grande ecossistema de modelos locais no Mac.
website: https://github.com/ml-explore/mlx
company: apple
logo_url: ''
category: devtools
category_name: Ferramentas para desenvolvedores
price: Free
featured: false
rank: 7
alternatives:
- ollama
- lm-studio
- jan-ai
- openvino
- gpt4all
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
- collaboration
- machine_learning
- model_based
- community_driven
i18n_source: 'cd39304d9232'
---

O MLX é a resposta da Apple à pergunta de como rodar e treinar bem modelos nos próprios chips. Os arrays do MLX ficam na memória unificada, então a CPU e a GPU trabalham sobre os mesmos dados sem copiá-los de um lado para o outro, o que combina com a forma como o Apple silicon é construído. O cálculo é preguiçoso e o framework pode compilar funções, e oferece interfaces conhecidas de Python e Swift, além de APIs em C++ e C, com uma API parecida com o NumPy e um pacote de nível mais alto parecido com o PyTorch.

Para modelos de linguagem, a peça-chave é o mlx-lm, um pacote que baixa, quantiza, executa e ajusta modelos do Hugging Face, com suporte a LoRA. Outros pacotes cobrem geração de imagens, fala e modelos de visão e linguagem, e muitos apps e ferramentas do Mac usam o MLX como motor. A comunidade publica versões MLX da maioria dos modelos abertos populares logo após o lançamento, em vários níveis de quantização.

O MLX é gratuito e de código aberto sob a licença MIT. É a escolha natural para desenvolvedores e pesquisadores que trabalham em um Mac e querem a melhor velocidade local, e pode rodar modelos muito maiores do que cabem na maioria das placas de vídeo de consumo, desde que o Mac tenha memória suficiente. Não é voltado ao treinamento em larga escala em GPUs da NVIDIA, embora trabalhos recentes tenham adicionado suporte a CUDA.
