---
title: Unsloth
name: Unsloth
subtitle: Biblioteca de código abierto que ajusta modelos de lenguaje más rápido y con mucha menos memoria de GPU
slug: unsloth
description: Unsloth es un conjunto de herramientas de código abierto para el ajuste fino y el aprendizaje por refuerzo de modelos de lenguaje. Unos kernels de GPU escritos a mano aceleran el entrenamiento y reducen el uso de memoria, de modo que se pueden ajustar modelos grandes en una sola GPU de consumo o gratuita en la nube.
website: https://unsloth.ai
logo_url: ''
category: devtools
category_name: Herramientas para desarrolladores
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

Unsloth ataca un problema habitual: el ajuste fino de un modelo necesita más memoria de GPU de la que tiene la mayoría. El proyecto reescribe como kernels optimizados las partes pesadas del entrenamiento, como la atención y el paso hacia atrás, y comunica aproximadamente el doble de velocidad con una gran reducción de memoria sin cambiar la precisión. En la práctica significa que puedes ajustar modelos de entre 7.000 y 70.000 millones de parámetros en una sola GPU, o en las GPU gratuitas de los servicios de cuadernos.

Funciona con el ecosistema de Hugging Face y admite modelos abiertos populares de las familias Llama, Qwen, Gemma y DeepSeek, LoRA y ajuste fino completo, y los métodos de aprendizaje por refuerzo usados para los modelos de razonamiento. Hay cuadernos listos de Colab y Kaggle que recorren los pasos, y los modelos se pueden exportar a GGUF para llama.cpp y Ollama o guardar en formatos estándar. El equipo también publica versiones cuantizadas de modelos nuevos poco después de su lanzamiento.

La biblioteca principal es gratuita y de código abierto, con niveles de pago para un entrenamiento multi-GPU más rápido y soporte empresarial. Unsloth va bien para desarrolladores, investigadores y aficionados que quieren adaptar un modelo a sus propios datos sin alquilar un clúster. Quien haga preentrenamiento a gran escala seguirá usando frameworks más pesados.
