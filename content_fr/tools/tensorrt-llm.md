---
title: TensorRT-LLM
name: TensorRT-LLM
subtitle: La bibliothèque open source de NVIDIA pour l'inférence rapide de grands modèles de langage sur GPU NVIDIA
slug: tensorrt-llm
description: TensorRT-LLM est la bibliothèque open source de NVIDIA pour optimiser et exécuter de grands modèles de langage sur GPU NVIDIA. Elle fournit des noyaux optimisés, la quantification vers des formats de faible précision, le traitement par lots en vol et le parallélisme multi-GPU, et se trouve sous les produits d'inférence de NVIDIA.
website: https://github.com/NVIDIA/TensorRT-LLM
company: nvidia
logo_url: ''
category: devtools
category_name: Outils de développement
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

TensorRT-LLM est l'endroit où NVIDIA place ses optimisations d'inférence pour les modèles de langage. Elle fournit une API Python pour définir et construire des modèles, ainsi que des noyaux d'attention très réglés, un cache clé-valeur paginé, le traitement par lots en vol, le décodage spéculatif et la prise en charge de formats de faible précision comme FP8 et FP4 sur les GPU récents. L'objectif est d'obtenir le plus de tokens par seconde et le coût par token le plus bas sur du matériel NVIDIA.

Elle prend en charge le parallélisme de tenseurs, de pipeline et d'experts pour exécuter un seul modèle sur de nombreux GPU et nœuds, ce qui compte pour les plus grands modèles en mélange d'experts. C'est le moteur des microservices NVIDIA NIM ; elle fonctionne avec Triton Inference Server et le framework de service Dynamo, et peut aussi s'utiliser via son propre serveur. De nombreux modèles ouverts populaires disposent de configurations prêtes à l'emploi.

La bibliothèque est gratuite et open source et ne fonctionne que sur les GPU NVIDIA, ce qui est sa contrepartie. Par rapport à vLLM ou SGLang, elle peut être plus rapide sur du matériel NVIDIA pour les modèles bien pris en charge, au prix d'une mise en place plus exigeante et d'un couplage plus fort avec l'outillage NVIDIA. Elle convient aux équipes standardisées sur NVIDIA qui veulent tirer le dernier point de performance de leurs GPU.
