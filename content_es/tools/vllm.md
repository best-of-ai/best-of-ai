---
title: vLLM
name: vLLM
subtitle: Motor de código abierto de alto rendimiento para servir grandes modelos de lenguaje, construido en torno a PagedAttention
slug: vllm
description: vLLM es un motor de inferencia y servicio de código abierto para modelos de lenguaje. Agrupa las peticiones de forma continua, gestiona la memoria de la GPU con PagedAttention, expone una API compatible con OpenAI y funciona en aceleradores de NVIDIA, AMD y otros.
website: https://vllm.ai
logo_url: ''
category: devtools
category_name: Herramientas para desarrolladores
price: Free
featured: false
rank: 8
alternatives:
- ollama
- bentoml
- nvidia-nim
- ray
- baseten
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
- api_available
- nlp
- model_based
- community_driven
i18n_source: '5e0dd51a1490'
---

vLLM nació en UC Berkeley y se convirtió en una de las formas habituales de servir modelos abiertos en producción. Su idea central, PagedAttention, guarda la caché de atención en bloques pequeños, igual que un sistema operativo pagina la memoria, lo que desperdicia mucha menos memoria de GPU que los enfoques anteriores. Combinada con el procesamiento por lotes continuo, que añade nuevas peticiones a un lote en marcha en lugar de esperar, permite atender a muchos más usuarios por GPU.

En la práctica lo apuntas a un modelo de Hugging Face, arrancas un servidor y lo llamas mediante una API compatible con OpenAI, así que el código de cliente existente funciona con pocos cambios. Admite modelos cuantizados, paralelismo de tensores y de canalización en muchas GPU, decodificación especulativa, caché de prefijos y modelos multimodales y de mezcla de expertos, y las nuevas familias de modelos suelen quedar soportadas rápido. La compatibilidad de hardware va más allá de NVIDIA, con GPU de AMD, TPU y otros aceleradores.

vLLM es gratuito con licencia Apache 2.0 y lo aloja la PyTorch Foundation, con contribuciones de muchas empresas. Está pensado para equipos que ejecutan su propia inferencia, desde una sola máquina con GPU hasta grandes clústeres. Es más de lo que necesita un aficionado para chatear con un modelo local, donde Ollama o llama.cpp son más sencillos, pero es el punto de partida habitual cuando importan el rendimiento y el coste por token.
