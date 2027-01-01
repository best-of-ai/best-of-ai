---
title: llama.cpp
name: llama.cpp
subtitle: Moteur d'inférence en C/C++ qui exécute de grands modèles de langage sur portables, téléphones et serveurs avec peu de configuration
slug: llama-cpp
description: llama.cpp est un moteur open source pour exécuter des modèles de langage en local. Il utilise le format compact GGUF et la quantification pour faire tenir de grands modèles dans peu de mémoire, fonctionne sur CPU et sur la plupart des GPU et inclut un serveur compatible OpenAI.
website: https://github.com/ggml-org/llama.cpp
logo_url: ''
category: devtools
category_name: Outils de développement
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

llama.cpp est le projet qui a rendu pratique l'exécution d'un modèle de langage sur un ordinateur ordinaire. Écrit en C et C++ purs avec peu de dépendances, il charge des modèles au format GGUF et les exécute sur un CPU, sur Apple Silicon via Metal, et sur des GPU NVIDIA, AMD, Vulkan et d'autres back ends. Une quantification poussée, jusqu'à quelques bits par poids, réduit la mémoire dont un modèle a besoin, ce qui permet à un portable ou à un téléphone de faire tourner des modèles qui demandaient autrefois une carte de centre de données.

Au-delà de la bibliothèque, il fournit des outils en ligne de commande pour discuter, mesurer les performances et convertir des modèles, ainsi que llama-server, un serveur léger qui expose une API compatible OpenAI et une interface web de base. Il permet de répartir un modèle entre la mémoire du GPU et celle du CPU, prend en charge la sortie contrainte par grammaire, le décodage spéculatif et les modèles multimodaux, et les nouvelles architectures y apparaissent souvent dans les jours qui suivent leur sortie.

De nombreux outils locaux populaires sont construits dessus. Ollama, LM Studio et Jan utilisent llama.cpp ou sa bibliothèque ggml sous-jacente pour l'inférence ; l'utiliser directement donne le même moteur sans l'enveloppe. Il est gratuit et open source, et c'est le bon choix quand on veut contrôler les options, les compilations et les performances. Il est moins accueillant qu'une application toute prête, puisqu'il faut compiler ou télécharger des binaires et gérer soi-même les fichiers de modèles.
