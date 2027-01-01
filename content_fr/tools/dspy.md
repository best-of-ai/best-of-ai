---
title: DSPy
name: DSPy
subtitle: Le framework open source de Stanford pour programmer des modèles de langage et optimiser les prompts automatiquement
slug: dspy
description: DSPy est un framework open source de Stanford NLP pour construire des programmes à base de modèles de langage. On déclare ce que doit faire chaque étape sous forme de signature typée et l'on compose des modules, puis un optimiseur règle les prompts, les exemples ou les poids selon une métrique que l'on définit.
website: https://dspy.ai
logo_url: ''
category: devtools
category_name: Outils de développement
price: Free
featured: false
rank: 6
alternatives:
- langchain
- llamaindex
- haystack
- promptfoo
- humanloop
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
i18n_source: '8383b5d23c36'
---

DSPy part du constat que les prompts écrits à la main sont fragiles : on change le modèle ou les données, et le prompt cesse de fonctionner. Au lieu d'écrire du texte de prompt, on écrit une signature qui dit ce qui entre et ce qui sort, par exemple une question et une réponse courte, et l'on choisit un module comme Predict, ChainOfThought ou ReAct. Le framework en tire des prompts pour le modèle utilisé, de sorte que le même programme peut tourner sur différents modèles.

Sa particularité est l'optimisation. On fournit quelques exemples et une métrique qui note les sorties, et un optimiseur comme MIPROv2 ou GEPA cherche de meilleures instructions et de meilleurs exemples few-shot, ou affine des poids, pour améliorer le score. Les pipelines comme la génération augmentée par récupération, la classification et les boucles d'agents deviennent plus systématiques à améliorer, et changer de modèle revient à réoptimiser plutôt qu'à réécrire.

DSPy est gratuit et open source sous licence MIT et fonctionne avec la plupart des fournisseurs de modèles via LiteLLM. Il récompense ceux qui sont à l'aise pour raisonner en métriques et en jeux d'évaluation, et sa courbe d'apprentissage est plus raide que celle de l'appel direct d'un modèle. Les équipes qui ont des tâches mesurables et quelques données étiquetées en tirent le plus.
