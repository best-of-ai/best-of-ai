---
title: TensorRT-LLM
name: TensorRT-LLM
subtitle: La biblioteca de código abierto de NVIDIA para la inferencia rápida de grandes modelos de lenguaje en GPU de NVIDIA
slug: tensorrt-llm
description: TensorRT-LLM es la biblioteca de código abierto de NVIDIA para optimizar y ejecutar grandes modelos de lenguaje en GPU de NVIDIA. Ofrece kernels ajustados, cuantización a formatos de baja precisión, procesamiento por lotes en vuelo y paralelismo multi-GPU, y está debajo de los productos de inferencia de NVIDIA.
website: https://github.com/NVIDIA/TensorRT-LLM
company: nvidia
logo_url: ''
category: devtools
category_name: Herramientas para desarrolladores
price: Free
featured: false
rank: 6
alternatives:
- nvidia-nim
- bentoml
- ray
- baseten
- nvidia-cuda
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
i18n_source: 'b05344cdfad4'
---

TensorRT-LLM es donde NVIDIA reúne sus optimizaciones de inferencia para modelos de lenguaje. Aporta una API de Python para definir y construir modelos, además de kernels de atención muy ajustados, caché de clave-valor paginada, procesamiento por lotes en vuelo, decodificación especulativa y soporte de formatos de baja precisión como FP8 y FP4 en las GPU recientes. El objetivo es conseguir el máximo de tokens por segundo y el menor coste por token en hardware de NVIDIA.

Admite paralelismo de tensores, de canalización y de expertos para ejecutar un solo modelo en muchas GPU y nodos, algo importante para los mayores modelos de mezcla de expertos. Es el motor que hay detrás de los microservicios NVIDIA NIM y funciona con Triton Inference Server y con el framework de servicio Dynamo, y también puede usarse mediante su propio servidor. Muchos modelos abiertos populares tienen configuraciones ya preparadas.

La biblioteca es gratuita y de código abierto y solo funciona en GPU de NVIDIA, que es su contrapartida. Frente a vLLM o SGLang, puede ser más rápida en hardware de NVIDIA para los modelos bien soportados, a costa de una configuración más exigente y de un acoplamiento mayor a las herramientas de NVIDIA. Encaja con equipos que se han estandarizado en NVIDIA y quieren sacar el último punto de rendimiento a sus GPU.
