---
title: SGLang
name: SGLang
subtitle: Framework de service open source rapide pour modèles de langage, avec cache de préfixes et sortie structurée
slug: sglang
description: SGLang est un framework de service et une interface de programmation open source pour les modèles de langage et multimodaux. Son RadixAttention réutilise les préfixes en cache d'une requête à l'autre, gère efficacement la sortie structurée et passe à l'échelle sur de nombreux GPU.
website: https://github.com/sgl-project/sglang
logo_url: ''
category: devtools
category_name: Outils de développement
price: Free
featured: false
rank: 6
alternatives:
- bentoml
- nvidia-nim
- ray
- baseten
- together-ai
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
- multimodal
- model_based
- fast
- community_driven
i18n_source: '872ecd544424'
---

SGLang est né à LMSYS et à UC Berkeley comme un environnement d'exécution rapide et aussi comme un langage pour écrire des programmes qui appellent les modèles plusieurs fois. L'environnement d'exécution est la partie que la plupart des gens utilisent. Son RadixAttention conserve dans un arbre le cache des préfixes de prompt partagés : les requêtes qui commencent par le même prompt système, les mêmes exemples ou le même historique de conversation évitent un travail déjà fait. Cela aide beaucoup dans les chats, les boucles d'agents et les pipelines de recherche, où les prompts se répètent.

Il intègre aussi le décodage contraint, de sorte que la sortie peut être forcée de respecter un schéma JSON ou une grammaire sans fort ralentissement, ainsi que le traitement par lots continu, le décodage spéculatif, la quantification et le parallélisme sur de nombreux GPU. Pour de très grands modèles en mélange d'experts, il prend en charge le parallélisme d'experts et la séparation des étapes de prefill et de decode sur des machines différentes. Il expose un serveur compatible OpenAI, si bien que la plupart du code client fonctionne sans changement.

SGLang est gratuit et open source, et plusieurs laboratoires d'IA et fournisseurs de cloud l'utilisent en production, souvent comme alternative à vLLM. Le plus rapide des deux dépend du modèle et de la charge ; les équipes mesurent donc généralement les deux. Il convient aux ingénieurs qui exploitent leur propre inférence et doivent gagner en débit ou obtenir une sortie structurée fiable.
