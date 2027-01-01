---
title: DSPy
name: DSPy
subtitle: O framework de código aberto de Stanford para programar modelos de linguagem e otimizar prompts automaticamente
slug: dspy
description: O DSPy é um framework de código aberto da Stanford NLP para construir programas com modelos de linguagem. Você declara o que cada etapa deve fazer como uma assinatura tipada e combina módulos, e depois um otimizador ajusta prompts, exemplos ou pesos de acordo com uma métrica que você define.
website: https://dspy.ai
logo_url: ''
category: devtools
category_name: Ferramentas para desenvolvedores
price: Free
featured: false
rank: 6
alternatives:
- langchain
- llamaindex
- haystack
- promptfoo
- humanloop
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
i18n_source: '8383b5d23c36'
---

O DSPy parte da queixa de que prompts escritos à mão são frágeis: você muda o modelo ou os dados e o prompt para de funcionar. Em vez de escrever o texto do prompt, você escreve uma assinatura que diz o que entra e o que sai, como uma pergunta e uma resposta curta, e escolhe um módulo como Predict, ChainOfThought ou ReAct. O framework transforma isso em prompts para o modelo que você usar, de modo que o mesmo programa pode rodar em modelos diferentes.

O diferencial é a otimização. Você fornece alguns exemplos e uma métrica que pontua as saídas, e um otimizador como o MIPROv2 ou o GEPA busca instruções e exemplos few-shot melhores, ou ajusta pesos, para subir a pontuação. Isso torna pipelines como geração aumentada por recuperação, classificação e laços de agentes mais sistemáticos de melhorar, e trocar de modelo vira uma reotimização em vez de uma reescrita.

O DSPy é gratuito e de código aberto sob a licença MIT e funciona com a maioria dos provedores de modelos via LiteLLM. Recompensa quem se sente à vontade pensando em métricas e conjuntos de avaliação, e tem uma curva de aprendizado mais íngreme do que chamar um modelo diretamente. Equipes com tarefas mensuráveis e alguns dados rotulados aproveitam mais.
