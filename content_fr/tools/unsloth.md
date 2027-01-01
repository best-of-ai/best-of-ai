---
title: Unsloth
name: Unsloth
subtitle: Bibliothèque open source qui affine les modèles de langage plus vite et avec bien moins de mémoire GPU
slug: unsloth
description: Unsloth est une boîte à outils open source pour l'affinage et l'apprentissage par renforcement des modèles de langage. Des noyaux GPU écrits à la main accélèrent l'entraînement et réduisent l'usage de mémoire, si bien que de grands modèles peuvent être affinés sur un seul GPU grand public ou gratuit dans le cloud.
website: https://unsloth.ai
logo_url: ''
category: devtools
category_name: Outils de développement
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

Unsloth s'attaque à un problème courant : affiner un modèle demande plus de mémoire GPU que la plupart des gens n'en ont. Le projet réécrit sous forme de noyaux optimisés les parties lourdes de l'entraînement, comme l'attention et la passe arrière, et annonce environ deux fois plus de vitesse avec une forte réduction de mémoire sans changer la précision. Concrètement, on peut affiner des modèles de 7 à 70 milliards de paramètres sur un seul GPU, ou sur les GPU gratuits des services de notebooks.

Il fonctionne avec l'écosystème Hugging Face et prend en charge des modèles ouverts populaires des familles Llama, Qwen, Gemma et DeepSeek, LoRA et l'affinage complet, ainsi que les méthodes d'apprentissage par renforcement employées pour les modèles de raisonnement. Des notebooks Colab et Kaggle prêts à l'emploi détaillent les étapes, et les modèles peuvent être exportés en GGUF pour llama.cpp et Ollama ou enregistrés dans des formats standard. L'équipe publie aussi des versions quantifiées des nouveaux modèles peu après leur sortie.

La bibliothèque principale est gratuite et open source, avec des niveaux payants pour un entraînement multi-GPU plus rapide et un support entreprise. Unsloth convient aux développeurs, chercheurs et passionnés qui veulent adapter un modèle à leurs propres données sans louer un cluster. Qui fait du préentraînement à grande échelle continuera d'utiliser des frameworks plus lourds.
