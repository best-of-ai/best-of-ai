---
title: MLX
name: MLX
subtitle: El framework de arrays de código abierto de Apple para aprendizaje automático rápido en Apple silicon con memoria unificada
slug: mlx
description: MLX es un framework de arrays de código abierto del equipo de investigación en aprendizaje automático de Apple, diseñado para Apple silicon. Usa memoria unificada para que los arrays vivan en un solo lugar para la CPU y la GPU, ofrece API parecidas a NumPy y a PyTorch, y sostiene un amplio ecosistema de modelos locales en el Mac.
website: https://github.com/ml-explore/mlx
company: apple
logo_url: ''
category: devtools
category_name: Herramientas para desarrolladores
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

MLX es la respuesta de Apple a cómo ejecutar y entrenar bien modelos en sus propios chips. Los arrays de MLX viven en memoria unificada, de modo que la CPU y la GPU trabajan con los mismos datos sin copiarlos de un lado a otro, algo que encaja con cómo está construido Apple silicon. El cálculo es perezoso y el framework puede compilar funciones, y ofrece interfaces conocidas de Python y Swift además de API en C++ y C, con una API parecida a NumPy y un paquete de nivel superior parecido a PyTorch.

Para modelos de lenguaje, la pieza clave es mlx-lm, un paquete que descarga, cuantiza, ejecuta y ajusta modelos de Hugging Face, con soporte de LoRA. Otros paquetes cubren la generación de imágenes, la voz y los modelos de visión y lenguaje, y muchas apps y herramientas del Mac usan MLX como motor. La comunidad publica versiones MLX de la mayoría de los modelos abiertos populares poco después de su lanzamiento, en varios niveles de cuantización.

MLX es gratuito y de código abierto con licencia MIT. Es la opción natural para desarrolladores e investigadores que trabajan en un Mac y quieren la mejor velocidad local, y puede ejecutar modelos mucho mayores de lo que caben en la mayoría de las tarjetas gráficas de consumo, siempre que el Mac tenga memoria suficiente. No se dirige al entrenamiento a gran escala en GPU de NVIDIA, aunque un trabajo reciente añadió soporte de CUDA.
