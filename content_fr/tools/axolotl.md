---
title: Axolotl
name: Axolotl
subtitle: Outil open source piloté par configuration pour affiner des modèles de langage avec de nombreuses méthodes et GPU
slug: axolotl
description: Axolotl est un framework open source qui affine des modèles de langage à partir d'un seul fichier de configuration YAML. Il prend en charge l'affinage complet, LoRA et QLoRA, le réglage par préférences et l'apprentissage par renforcement, et passe d'un GPU à plusieurs.
website: https://axolotl.ai
logo_url: ''
category: devtools
category_name: Outils de développement
price: Free
featured: false
rank: 6
alternatives:
- together-ai
- amazon-sagemaker
- vertex-ai
- replicate
- weights-biases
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
- machine_learning
- nlp
- training
- model_based
- community_driven
i18n_source: '905007d444a8'
---

Axolotl repose sur une idée simple : décrire une exécution d'entraînement dans un fichier YAML et laisser l'outil faire le reste. Le fichier nomme le modèle de base, les jeux de données et leurs formats, la méthode et les hyperparamètres, et Axolotl s'occupe de la tokenisation, du regroupement des échantillons, du lancement du travail et de l'enregistrement du résultat. Les exécutions sont ainsi faciles à reproduire, à partager et à ajuster, ce qui explique sa popularité auprès de ceux qui affinent régulièrement des modèles.

Il prend en charge un large éventail de méthodes : affinage complet, LoRA et QLoRA, méthodes d'optimisation de préférences comme DPO et apprentissage par renforcement pour les modèles de raisonnement. Il s'appuie sur la pile Hugging Face et ajoute l'entraînement multi-GPU et multi-nœuds avec des outils comme DeepSpeed et FSDP, les longs contextes, la quantification et de nombreuses familles de modèles ouverts. Les recettes de la communauté constituent un bon point de départ pour les modèles populaires.

Axolotl est gratuit et open source. Il demande plus de connaissances de mise en place qu'un outil à base de notebooks comme Unsloth et offre en échange un contrôle plus fin de l'entraînement. Il convient aux ingénieurs en apprentissage automatique et aux petites équipes qui affinent des modèles ouverts sur des GPU loués ou leurs propres serveurs et veulent une configuration reproductible plutôt que des scripts improvisés.
