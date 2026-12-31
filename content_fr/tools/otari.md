---
title: Otari
name: Otari
subtitle: Passerelle IA open source de Mozilla AI pour n'importe quel modèle, avec clés, budgets et suivi d'usage
slug: otari
description: Otari est une passerelle IA open source qui expose un seul point d'accès compatible OpenAI et Anthropic pour plus de 40 fournisseurs. Elle ajoute des clés virtuelles, des budgets, des garde-fous et un suivi d'usage, et tu peux l'héberger toi-même ou utiliser la version hébergée.
website: https://otari.ai
logo_url: ''
category: devtools
category_name: Outils de développement
price: Free
featured: false
rank: 5
alternatives:
- openrouter
- litellm
- portkey
- helicone
- cloudflare-ai-gateway
date: '2026-12-06'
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
- community_driven
i18n_source: 'aa4a5062b77d'
---

Otari se place entre tes applications et les fournisseurs de modèles. Elle authentifie chaque requête, résout les identifiants du fournisseur, qui restent derrière la passerelle, applique les budgets avant l'envoi de l'appel et enregistre l'usage ensuite. Les appels aux fournisseurs passent par any-llm, la bibliothèque de Mozilla AI.

Tu peux émettre des clés révocables limitées à un utilisateur, un espace de travail ou un modèle, définir des politiques de routage avec repli, comparer des modèles dans un playground et suivre les dépenses par modèle. Un outil en ligne de commande connecte Claude Code, Codex, OpenCode et pi à la passerelle avec une seule commande de configuration.

Elle est publiée sous licence Apache-2.0 et fonctionne avec ta propre base de données et tes clés de fournisseur, avec une option hébergée par Mozilla AI. Otari se place ainsi dans le même espace que LiteLLM, Portkey et OpenRouter, et se distingue par un hébergement entièrement autonome et un code open source.
