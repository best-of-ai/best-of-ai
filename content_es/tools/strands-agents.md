---
title: Strands Agents
name: Strands Agents
subtitle: El SDK de código abierto de AWS que crea agentes con un enfoque guiado por el modelo en pocas líneas de código
slug: strands-agents
description: Strands Agents es un SDK de código abierto de AWS para crear agentes de IA. Adopta un enfoque guiado por el modelo, en el que el modelo de lenguaje planifica y elige las herramientas por sí mismo, admite muchos proveedores de modelos y MCP, y funciona desde un portátil hasta servicios de AWS como Bedrock AgentCore.
website: https://strandsagents.com
company: amazon
logo_url: ''
category: ai-agents
category_name: Agentes de IA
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

Strands Agents se basa en la idea de que los modelos actuales pueden planificar y elegir herramientas por su cuenta, así que el desarrollador aporta sobre todo un prompt y un conjunto de herramientas en lugar de dibujar un diagrama de flujo. Un agente básico ocupa unas pocas líneas de Python: eliges un modelo, enumeras las herramientas que puede usar y llamas al agente con una tarea. El SDK ejecuta el bucle de razonamiento, llamadas a herramientas y observación hasta que el trabajo está hecho.

No se limita a AWS. Admite Amazon Bedrock, Anthropic, OpenAI, Ollama y otros proveedores, convierte cualquier función de Python en una herramienta y funciona con servidores MCP y con el protocolo Agent2Agent. Para diseños mayores ofrece patrones con varios agentes, como agentes como herramientas, enjambres y grafos, y emite trazas de OpenTelemetry para la observabilidad. Hay una versión en TypeScript junto a la de Python.

Strands es gratuito con licencia Apache 2.0. AWS lo usa en sus propios productos de agentes y se despliega con facilidad en Lambda, contenedores y Bedrock AgentCore. Va bien para desarrolladores que prefieren un framework mínimo y legible y que ya usan AWS. Los equipos que necesitan un flujo de control explícito y determinista pueden encontrar más adecuada una herramienta basada en grafos.
