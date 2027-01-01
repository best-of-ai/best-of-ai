---
title: llama.cpp
name: llama.cpp
subtitle: Motor de inferencia en C/C++ que ejecuta grandes modelos de lenguaje en portátiles, móviles y servidores con poca configuración
slug: llama-cpp
description: llama.cpp es un motor de código abierto para ejecutar modelos de lenguaje en local. Usa el formato compacto GGUF y la cuantización para que los modelos grandes quepan en poca memoria, funciona en CPU y en la mayoría de las GPU e incluye un servidor compatible con OpenAI.
website: https://github.com/ggml-org/llama.cpp
logo_url: ''
category: devtools
category_name: Herramientas para desarrolladores
price: Free
featured: false
rank: 9
alternatives:
- ollama
- lm-studio
- jan-ai
- gpt4all
- openvino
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
i18n_source: '4ca14b2ad73b'
---

llama.cpp es el proyecto que hizo práctico ejecutar un modelo de lenguaje en un ordenador corriente. Escrito en C y C++ puros con pocas dependencias, carga modelos en formato GGUF y los ejecuta en una CPU, en Apple Silicon mediante Metal y en GPU de NVIDIA, AMD, Vulkan y otros back ends. Una cuantización agresiva, de hasta unos pocos bits por peso, reduce la memoria que necesita un modelo, lo que permite que un portátil o un móvil ejecute modelos que antes requerían una tarjeta de centro de datos.

Además de la biblioteca, incluye herramientas de línea de comandos para chatear, medir rendimiento y convertir modelos, y llama-server, un servidor ligero que expone una API compatible con OpenAI y una interfaz web básica. Admite repartir un modelo entre la memoria de la GPU y la de la CPU, salida restringida por gramática, decodificación especulativa y modelos multimodales, y las arquitecturas nuevas suelen aparecer en él a los pocos días de salir.

Muchas herramientas locales populares se construyen sobre él. Ollama, LM Studio y Jan usan llama.cpp o su biblioteca ggml subyacente para la inferencia, así que usarlo directamente te da el mismo motor sin el envoltorio. Es gratuito y de código abierto, y es la elección adecuada cuando quieres control sobre opciones, compilaciones y rendimiento. Es menos cómodo que una app empaquetada, porque compilas o descargas binarios y gestionas tú mismo los archivos de los modelos.
