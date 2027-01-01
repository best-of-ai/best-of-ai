---
title: Agent Development Kit
name: Agent Development Kit
subtitle: El conjunto de herramientas de código abierto de Google, orientado al código, para crear, probar y desplegar agentes de IA
slug: google-adk
description: Agent Development Kit (ADK) es el framework de código abierto de Google para crear agentes y sistemas multiagente en Python, Java, Go y TypeScript. Está ajustado para Gemini y Google Cloud, pero funciona con otros modelos, e incluye herramientas de evaluación y despliegue.
website: https://google.github.io/adk-docs/
company: google
logo_url: ''
category: ai-agents
category_name: Agentes de IA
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

ADK es el framework que Google usa internamente para sus productos de agentes, publicado como código abierto. Defines los agentes en código, les das herramientas y los compones en flujos: canalizaciones secuenciales y paralelas, bucles y equipos de agentes que se delegan trabajo entre sí. Como los agentes son código normal, es fácil versionarlos, probarlos y revisarlos, algo que atrae a los ingenieros de software a quienes no gustan los constructores de arrastrar y soltar.

El kit incluye una interfaz local para desarrolladores para ejecutar e inspeccionar agentes, una forma de definir conjuntos de evaluación y puntuar el comportamiento de los agentes, y soporte integrado de sesiones y memoria. Admite MCP para las herramientas y el protocolo Agent2Agent para hablar con agentes creados con otros frameworks. Las vías de despliegue incluyen Cloud Run, contenedores y Vertex AI Agent Engine, de modo que el paso del portátil a producción es corto en Google Cloud.

ADK es gratuito con licencia Apache 2.0. Los modelos Gemini son los predeterminados, pero también funciona con otros modelos mediante LiteLLM y conectores similares. Es una opción sensata para equipos que ya están en Google Cloud o en Gemini, o para quien quiera un framework orientado al código con evaluación integrada. Es más joven que LangChain y LangGraph, así que el ecosistema de terceros es menor.
