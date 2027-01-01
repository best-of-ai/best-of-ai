---
title: Agent Development Kit
name: Agent Development Kit
subtitle: La boîte à outils open source de Google, centrée sur le code, pour créer, tester et déployer des agents d'IA
slug: google-adk
description: Agent Development Kit (ADK) est le framework open source de Google pour construire des agents et des systèmes multi-agents en Python, Java, Go et TypeScript. Il est réglé pour Gemini et Google Cloud mais fonctionne avec d'autres modèles, et inclut des outils d'évaluation et de déploiement.
website: https://google.github.io/adk-docs/
company: google
logo_url: ''
category: ai-agents
category_name: Agents d'IA
price: Free
featured: false
rank: 6
alternatives:
- langgraph
- crewai
- autogen-ai
- smolagents
- openai-agents-sdk
date: '2026-12-31'
tags:
- ai_agent
- automation
- autonomous
- ai_assistants
- agents
- multi_agent
- task_automation
- orchestration
- agentic
- open_source
- cloud_based
- model_based
- community_driven
i18n_source: '38191e8a301d'
---

ADK est le framework que Google utilise en interne pour ses produits d'agents, publié en open source. On définit les agents dans le code, on leur donne des outils et on les assemble en flux : pipelines séquentiels et parallèles, boucles et équipes d'agents qui se délèguent du travail. Comme les agents sont du code ordinaire, ils sont faciles à versionner, tester et relire, ce qui plaît aux ingénieurs logiciels qui n'aiment pas les outils de glisser-déposer.

Le kit comprend une interface locale pour les développeurs afin d'exécuter et d'inspecter les agents, un moyen de définir des jeux d'évaluation et de noter le comportement des agents, et la prise en charge intégrée des sessions et de la mémoire. Il prend en charge MCP pour les outils et le protocole Agent2Agent pour dialoguer avec des agents construits avec d'autres frameworks. Les voies de déploiement incluent Cloud Run, les conteneurs et Vertex AI Agent Engine : le passage de l'ordinateur portable à la production est court sur Google Cloud.

ADK est gratuit sous licence Apache 2.0. Les modèles Gemini sont ceux par défaut, mais il fonctionne aussi avec d'autres modèles via LiteLLM et des connecteurs similaires. C'est un choix raisonnable pour les équipes déjà sur Google Cloud ou Gemini, ou pour qui veut un framework centré sur le code avec évaluation intégrée. Il est plus jeune que LangChain et LangGraph ; l'écosystème tiers est donc plus petit.
