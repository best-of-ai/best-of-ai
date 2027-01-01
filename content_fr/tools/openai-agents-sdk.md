---
title: OpenAI Agents SDK
name: OpenAI Agents SDK
subtitle: Le framework open source léger d'OpenAI pour créer des agents avec transferts, garde-fous et traçage
slug: openai-agents-sdk
description: L'OpenAI Agents SDK est un petit framework open source, en Python et en JavaScript, pour créer des agents qui utilisent des outils, confient le travail à d'autres agents, vérifient les entrées et sorties avec des garde-fous et enregistrent des traces. Il fonctionne avec les modèles d'OpenAI et de nombreux autres.
website: https://openai.github.io/openai-agents-python/
company: openai
logo_url: ''
category: ai-agents
category_name: Agents d'IA
price: Free
featured: false
rank: 7
alternatives:
- langgraph
- crewai
- autogen-ai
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
- open_source
- model_based
- community_driven
i18n_source: '2a4561b76909'
---

L'Agents SDK est le successeur prêt pour la production de l'expérience précédente d'OpenAI, Swarm. Il garde un petit nombre de concepts : un agent est un modèle doté d'instructions et d'outils, un transfert passe une conversation à un autre agent, un garde-fou valide l'entrée ou la sortie, et une session conserve la mémoire d'un tour à l'autre. Une boucle d'exécution appelle le modèle, exécute les appels d'outils et continue jusqu'à ce que l'agent produise une réponse finale.

Le traçage est intégré : chaque exécution enregistre les appels au modèle, les appels d'outils et les transferts, que l'on peut examiner dans le tableau de bord d'OpenAI ou envoyer à d'autres outils d'observabilité. Les outils peuvent être des fonctions Python, des outils hébergés comme la recherche web et la recherche de fichiers, ou des serveurs MCP, et le SDK prend en charge les agents vocaux sur la Realtime API. Malgré son nom, il n'est pas lié à un seul fournisseur : il peut appeler d'autres modèles via une interface compatible.

Il est gratuit et open source sous licence MIT, et l'on ne paie que l'usage des modèles. Le SDK est un bon point de départ pour les développeurs qui veulent une façon simple et lisible de construire des flux multi-agents sans apprendre un gros framework. Les équipes qui ont besoin de graphes longs, à état et à exécution durable préféreront peut-être un outil plus lourd comme LangGraph.
