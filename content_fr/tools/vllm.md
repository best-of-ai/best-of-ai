---
title: vLLM
name: vLLM
subtitle: Moteur open source à haut débit pour servir de grands modèles de langage, construit autour de PagedAttention
slug: vllm
description: vLLM est un moteur d'inférence et de service open source pour les modèles de langage. Il regroupe les requêtes en continu, gère la mémoire du GPU avec PagedAttention, expose une API compatible OpenAI et fonctionne sur des accélérateurs NVIDIA, AMD et autres.
website: https://vllm.ai
logo_url: ''
category: devtools
category_name: Outils de développement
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

vLLM est né à UC Berkeley et est devenu l'une des façons courantes de servir des modèles ouverts en production. Son idée centrale, PagedAttention, stocke le cache d'attention par petits blocs, comme un système d'exploitation pagine la mémoire, ce qui gaspille bien moins de mémoire GPU que les approches antérieures. Associée au traitement par lots continu, qui ajoute de nouvelles requêtes à un lot en cours au lieu d'attendre, elle permet de servir bien plus d'utilisateurs par GPU.

En pratique, on le pointe vers un modèle de Hugging Face, on démarre un serveur et on l'appelle via une API compatible OpenAI : le code client existant fonctionne avec peu de changements. Il prend en charge les modèles quantifiés, le parallélisme de tenseurs et de pipeline sur de nombreux GPU, le décodage spéculatif, la mise en cache des préfixes et les modèles multimodaux et en mélange d'experts, et les nouvelles familles de modèles y sont généralement prises en charge rapidement. La prise en charge matérielle dépasse NVIDIA, avec des GPU AMD, des TPU et d'autres accélérateurs.

vLLM est gratuit sous licence Apache 2.0 et hébergé par la PyTorch Foundation, avec des contributions de nombreuses entreprises. Il vise les équipes qui exploitent leur propre inférence, d'une machine à un seul GPU jusqu'à de grands clusters. C'est plus que ce dont un amateur a besoin pour discuter avec un modèle local, où Ollama ou llama.cpp sont plus simples, mais c'est le point de départ habituel quand le débit et le coût par token comptent.
