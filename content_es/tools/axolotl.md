---
title: Axolotl
name: Axolotl
subtitle: Herramienta de código abierto basada en configuración para ajustar modelos de lenguaje con muchos métodos y GPU
slug: axolotl
description: Axolotl es un framework de código abierto que ajusta modelos de lenguaje a partir de un único archivo de configuración YAML. Admite ajuste fino completo, LoRA y QLoRA, ajuste por preferencias y aprendizaje por refuerzo, y escala desde una GPU hasta muchas.
website: https://axolotl.ai
logo_url: ''
category: devtools
category_name: Herramientas para desarrolladores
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

Axolotl se basa en una idea sencilla: describir una ejecución de entrenamiento en un archivo YAML y dejar que la herramienta se ocupe del resto. El archivo indica el modelo base, los conjuntos de datos y sus formatos, el método y los hiperparámetros, y Axolotl se encarga de tokenizar, empaquetar las muestras, lanzar el trabajo y guardar el resultado. Eso hace que las ejecuciones sean fáciles de reproducir, compartir y retocar, y por eso es popular entre quienes ajustan modelos con regularidad.

Admite una amplia gama de métodos, entre ellos el ajuste fino completo, LoRA y QLoRA, métodos de optimización de preferencias como DPO y el aprendizaje por refuerzo para modelos de razonamiento. Se apoya en la pila de Hugging Face y añade soporte para entrenamiento con varias GPU y varios nodos mediante herramientas como DeepSpeed y FSDP, longitudes de contexto largas, cuantización y muchas familias de modelos abiertos. Las recetas de la comunidad son un buen punto de partida para modelos populares.

Axolotl es gratuito y de código abierto. Pide más conocimientos de configuración que una herramienta basada en cuadernos como Unsloth y, a cambio, da un control más fino del entrenamiento. Encaja con ingenieros de aprendizaje automático y equipos pequeños que ajustan modelos abiertos en GPU alquiladas o en sus propios servidores y quieren una configuración repetible en lugar de scripts improvisados.
