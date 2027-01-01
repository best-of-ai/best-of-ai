---
title: Vercel AI SDK
name: Vercel AI SDK
subtitle: Boîte à outils TypeScript avec une seule API pour de nombreux fournisseurs d'IA, des hooks d'interface de chat en streaming et une sortie structurée typée
slug: vercel-ai-sdk
description: L'AI SDK est une boîte à outils TypeScript open source de Vercel pour intégrer des fonctions d'IA aux applications web. Il offre une interface unique pour de nombreux fournisseurs de modèles, diffuse les réponses dans des interfaces React, Vue, Svelte et Angular, et prend en charge l'appel d'outils, la sortie structurée et les agents.
website: https://ai-sdk.dev
company: vercel
logo_url: ''
category: devtools
category_name: Outils de développement
price: Free
featured: false
rank: 7
alternatives:
- langchain
- litellm
- llamaindex
- mastra
- openrouter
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
- model_based
- community_driven
i18n_source: '3faec3dccefb'
---

L'AI SDK résout les problèmes de plomberie quand on place un modèle de langage derrière une application web. Sa bibliothèque centrale propose des fonctions comme generateText, streamText et generateObject qui s'écrivent de la même façon que le modèle vienne d'OpenAI, d'Anthropic, de Google, de Mistral ou d'un serveur local : changer de fournisseur revient à modifier une ligne. La sortie structurée est vérifiée par rapport à un schéma, et l'on obtient des objets typés plutôt que des chaînes approximatives.

Côté interface, des hooks comme useChat et useCompletion gèrent le streaming des tokens, l'état des messages, les nouvelles tentatives et les résultats d'outils dans React et d'autres frameworks, ce qui supprime beaucoup de code répétitif des interfaces de chat. Le SDK couvre aussi l'appel d'outils, les boucles d'agents en plusieurs étapes, les clients MCP, la génération d'images et de voix, les embeddings et des middlewares pour la mise en cache et les garde-fous. Il fonctionne sur Node, sur les environnements d'exécution en périphérie et sur les plateformes sans serveur.

Il est gratuit et open source, et l'on ne paie que les fournisseurs de modèles. Le SDK est maintenu par Vercel et fonctionne partout, même si ses exemples penchent vers Next.js et l'AI Gateway de Vercel. C'est un choix évident pour les équipes JavaScript et TypeScript qui ajoutent du chat ou de la génération à des produits web, et moins pertinent pour le travail centré sur Python.
