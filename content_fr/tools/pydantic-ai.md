---
title: Pydantic AI
name: Pydantic AI
subtitle: Framework d'agents Python à typage sûr de l'équipe Pydantic, avec des sorties structurées validées
slug: pydantic-ai
description: Pydantic AI est un framework Python pour créer des agents, de l'équipe derrière Pydantic. Il s'appuie sur les annotations de types et les modèles Pydantic pour valider les entrées, les arguments d'outils et les sorties structurées, fonctionne avec de nombreux fournisseurs de modèles et s'intègre à la plateforme d'observabilité Logfire.
website: https://ai.pydantic.dev
logo_url: ''
category: ai-agents
category_name: Agents d'IA
price: Free
featured: false
rank: 6
alternatives:
- langchain
- langgraph
- crewai
- smolagents
- agno-ai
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
- collaboration
- integrations
- model_based
i18n_source: 'ab65158da2f5'
---

Pydantic AI vise à faire en sorte que construire avec des modèles de langage ressemble à du Python ordinaire et bien typé. Un agent se déclare avec un modèle, des instructions, les outils qu'il peut appeler et le type de résultat à renvoyer ; le framework valide la sortie du modèle par rapport à ce type et réessaie quand elle n'est pas conforme. Si vous utilisez déjà Pydantic ou FastAPI, les motifs vous seront familiers, et votre éditeur peut repérer de nombreuses erreurs avant toute exécution.

Il est agnostique côté modèle et prend en charge OpenAI, Anthropic, Google, Mistral, Ollama et de nombreux autres fournisseurs. Parmi ses fonctions : l'injection de dépendances pour transmettre des connexions de base de données ou des réglages aux outils, le streaming de sortie structurée, la prise en charge de MCP et une bibliothèque d'évaluation pour tester le comportement des agents. Pour les travaux de longue durée, il peut s'intégrer à des outils d'exécution durable comme Temporal, et des graphes sont disponibles quand il faut un flux de contrôle explicite.

Le framework est gratuit et open source sous licence MIT. La société de Pydantic propose aussi Logfire, un service d'observabilité qui trace les exécutions d'agents, dont l'usage est facultatif. Pydantic AI convient aux développeurs Python qui apprécient le typage sûr et la testabilité et veulent quelque chose de plus léger qu'un gros framework d'agents. Son écosystème d'intégrations prêtes à l'emploi est plus petit que celui de LangChain.
