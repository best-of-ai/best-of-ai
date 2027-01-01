---
title: Strands Agents
name: Strands Agents
subtitle: Le SDK open source d'AWS qui construit des agents selon une approche pilotée par le modèle en quelques lignes de code
slug: strands-agents
description: Strands Agents est un SDK open source d'AWS pour créer des agents d'IA. Il adopte une approche pilotée par le modèle, où le modèle de langage planifie et choisit lui-même les outils, prend en charge de nombreux fournisseurs de modèles et MCP, et fonctionne d'un ordinateur portable jusqu'aux services AWS comme Bedrock AgentCore.
website: https://strandsagents.com
company: amazon
logo_url: ''
category: ai-agents
category_name: Agents d'IA
price: Free
featured: false
rank: 5
alternatives:
- langgraph
- crewai
- autogen-ai
- smolagents
- amazon-bedrock-agentcore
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
- nlp
- model_based
- community_driven
i18n_source: '8f3bd8626207'
---

Strands Agents repose sur l'idée que les modèles actuels peuvent planifier et choisir des outils seuls : le développeur fournit surtout un prompt et un ensemble d'outils plutôt que de dessiner un organigramme. Un agent de base tient en quelques lignes de Python : on choisit un modèle, on liste les outils qu'il peut utiliser et on appelle l'agent avec une tâche. Le SDK exécute la boucle de raisonnement, d'appels d'outils et d'observation jusqu'à ce que le travail soit fait.

Il ne se limite pas à AWS. Il prend en charge Amazon Bedrock, Anthropic, OpenAI, Ollama et d'autres fournisseurs, transforme n'importe quelle fonction Python en outil et fonctionne avec les serveurs MCP et le protocole Agent2Agent. Pour des conceptions plus grandes, il offre des motifs multi-agents, comme les agents-outils, les essaims et les graphes, et émet des traces OpenTelemetry pour l'observabilité. Une version TypeScript existe aux côtés de celle en Python.

Strands est gratuit sous licence Apache 2.0. AWS l'utilise dans ses propres produits d'agents, et il se déploie facilement sur Lambda, dans des conteneurs et sur Bedrock AgentCore. Il convient aux développeurs qui préfèrent un framework minimal et lisible et qui utilisent déjà AWS. Les équipes qui ont besoin d'un flux de contrôle explicite et déterministe trouveront peut-être mieux dans un outil à base de graphes.
