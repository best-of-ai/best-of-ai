---
title: SGLang
name: SGLang
subtitle: Framework de servicio de código abierto y rápido para modelos de lenguaje, con caché de prefijos y salida estructurada
slug: sglang
description: SGLang es un framework de servicio y una interfaz de programación de código abierto para modelos de lenguaje y multimodales. Su RadixAttention reutiliza prefijos en caché entre peticiones, maneja la salida estructurada con eficiencia y escala en muchas GPU.
website: https://github.com/sgl-project/sglang
logo_url: ''
category: devtools
category_name: Herramientas para desarrolladores
price: Free
featured: false
rank: 6
alternatives:
- bentoml
- nvidia-nim
- ray
- baseten
- together-ai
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
- multimodal
- model_based
- fast
- community_driven
i18n_source: '872ecd544424'
---

SGLang nació en LMSYS y UC Berkeley como un entorno de ejecución rápido y a la vez un lenguaje para escribir programas que llaman a los modelos varias veces. El entorno de ejecución es la parte que más gente usa. Su RadixAttention guarda en un árbol la caché de los prefijos de prompt compartidos, de modo que las peticiones que empiezan con el mismo prompt de sistema, los mismos ejemplos o el mismo historial de conversación se saltan el trabajo ya hecho. Esto ayuda mucho en chats, bucles de agentes y canalizaciones de recuperación, donde los prompts se repiten.

También incluye soporte integrado para decodificación restringida, de forma que la salida puede forzarse a ajustarse a un esquema JSON o a una gramática sin una gran ralentización, además de procesamiento por lotes continuo, decodificación especulativa, cuantización y paralelismo en muchas GPU. Para modelos de mezcla de expertos muy grandes admite el paralelismo de expertos y separar las etapas de prefill y decode en máquinas distintas. Expone un servidor compatible con OpenAI, por lo que la mayoría del código de cliente funciona sin cambios.

SGLang es gratuito y de código abierto, y varios laboratorios de IA y proveedores de nube lo usan en producción, a menudo como alternativa a vLLM. Cuál es más rápido depende del modelo y de la carga, así que los equipos suelen medir ambos. Encaja con ingenieros que ejecutan su propia inferencia y necesitan exprimir el rendimiento o conseguir una salida estructurada fiable.
