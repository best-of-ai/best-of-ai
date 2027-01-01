---
title: DSPy
name: DSPy
subtitle: El framework de código abierto de Stanford para programar modelos de lenguaje y optimizar prompts automáticamente
slug: dspy
description: DSPy es un framework de código abierto de Stanford NLP para crear programas con modelos de lenguaje. Declaras lo que debe hacer cada paso como una firma tipada y compones módulos, y después un optimizador ajusta los prompts, los ejemplos o los pesos frente a una métrica que defines.
website: https://dspy.ai
logo_url: ''
category: devtools
category_name: Herramientas para desarrolladores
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

DSPy parte de la queja de que los prompts escritos a mano son frágiles: cambias el modelo o los datos y el prompt deja de funcionar. En lugar de escribir texto de prompt, escribes una firma que dice qué entra y qué sale, como una pregunta y una respuesta corta, y eliges un módulo como Predict, ChainOfThought o ReAct. El framework lo convierte en prompts para el modelo que uses, de modo que el mismo programa puede funcionar con modelos distintos.

Lo distintivo es la optimización. Aportas un puñado de ejemplos y una métrica que puntúa las salidas, y un optimizador como MIPROv2 o GEPA busca mejores instrucciones y ejemplos few-shot, o ajusta pesos, para subir la puntuación. Esto hace que canalizaciones como la generación aumentada por recuperación, la clasificación y los bucles de agentes sean más sistemáticas de mejorar, y que cambiar de modelo sea una reoptimización y no una reescritura.

DSPy es gratuito y de código abierto con licencia MIT y funciona con la mayoría de los proveedores de modelos mediante LiteLLM. Recompensa a quienes se sienten cómodos pensando en métricas y conjuntos de evaluación, y tiene una curva de aprendizaje más empinada que llamar a un modelo directamente. Los equipos con tareas medibles y algunos datos etiquetados son los que más provecho le sacan.
