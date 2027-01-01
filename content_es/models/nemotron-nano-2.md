---
title: Nemotron Nano 2
name: Nemotron Nano 2
slug: nemotron-nano-2
subtitle: El pequeño modelo de razonamiento abierto de NVIDIA, basado en un híbrido Mamba-Transformer para salidas largas más rápidas
description: El pequeño modelo de razonamiento abierto de NVIDIA, basado en un híbrido Mamba-Transformer para salidas largas más rápidas
company: nvidia
model_type: Reasoning
logo_url: ''
product_url: https://research.nvidia.com/labs/adlr/NVIDIA-Nemotron-Nano-2/
price: Free
rank: 5
release_date: '2025-08-18'
param_count: 9B and 12B
context_window_tokens: 128000
modality:
- text
open_weight: true
license: NVIDIA Open Model License
api_available: true
access_methods:
- API
- Self-hosted
runs_at_home: true
platforms:
- Hugging Face
- NVIDIA NIM
date: '2026-12-31'
tags:
- llm
- open-weight
- reasoning
- mamba
- efficient
extra_model_types:
- Language
i18n_source: 'df596656561b'
---

Nemotron Nano 2 es una familia de modelos de razonamiento pequeños de NVIDIA, con un modelo de chat de 9.000 millones de parámetros destilado de una base de 12.000 millones. Sustituye la mayoría de las capas de autoatención por capas Mamba-2, lo que mantiene rápida la generación cuando el modelo escribe cadenas largas de razonamiento: NVIDIA informa de hasta seis veces el rendimiento de Qwen3-8B en cargas de razonamiento, con una precisión igual o mayor. Maneja un contexto de 128K tokens en una sola GPU, permite limitar el presupuesto de razonamiento en ejecución y se publica con buena parte de sus datos de preentrenamiento bajo la NVIDIA Open Model License.
