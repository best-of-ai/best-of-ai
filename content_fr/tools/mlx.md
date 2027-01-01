---
title: MLX
name: MLX
subtitle: Le framework de tableaux open source d'Apple pour un apprentissage automatique rapide sur Apple silicon avec mémoire unifiée
slug: mlx
description: MLX est un framework de tableaux open source de l'équipe de recherche en apprentissage automatique d'Apple, conçu pour Apple silicon. Il utilise la mémoire unifiée pour que les tableaux résident au même endroit pour le CPU et le GPU, propose des API proches de NumPy et de PyTorch et porte un large écosystème de modèles locaux sur Mac.
website: https://github.com/ml-explore/mlx
company: apple
logo_url: ''
category: devtools
category_name: Outils de développement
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

MLX est la réponse d'Apple à la question de savoir comment bien exécuter et entraîner des modèles sur ses propres puces. Les tableaux de MLX résident en mémoire unifiée : le CPU et le GPU travaillent sur les mêmes données sans les copier de l'un à l'autre, ce qui correspond à la conception d'Apple silicon. Le calcul est paresseux et le framework peut compiler des fonctions ; il offre des interfaces Python et Swift familières ainsi que des API C++ et C, avec une API qui ressemble à NumPy et un paquet de plus haut niveau qui ressemble à PyTorch.

Pour les modèles de langage, la pièce essentielle est mlx-lm, un paquet qui télécharge, quantifie, exécute et affine des modèles de Hugging Face, avec prise en charge de LoRA. D'autres paquets couvrent la génération d'images, la parole et les modèles vision-langage, et de nombreuses applications et outils Mac utilisent MLX comme moteur. La communauté publie des versions MLX de la plupart des modèles ouverts populaires peu après leur sortie, à plusieurs niveaux de quantification.

MLX est gratuit et open source sous licence MIT. C'est le choix naturel des développeurs et chercheurs qui travaillent sur Mac et veulent la meilleure vitesse en local, et il peut exécuter des modèles bien plus gros que ce que contiennent la plupart des cartes graphiques grand public, à condition que le Mac ait assez de mémoire. Il ne vise pas l'entraînement à grande échelle sur les GPU NVIDIA, même si des travaux récents ont ajouté la prise en charge de CUDA.
