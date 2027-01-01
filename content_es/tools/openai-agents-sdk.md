---
title: OpenAI Agents SDK
name: OpenAI Agents SDK
subtitle: El framework ligero y de código abierto de OpenAI para crear agentes con traspasos, barreras de seguridad y trazas
slug: openai-agents-sdk
description: El OpenAI Agents SDK es un framework pequeño y de código abierto, en Python y JavaScript, para crear agentes que usan herramientas, traspasan el trabajo a otros agentes, comprueban entradas y salidas con barreras de seguridad y registran trazas. Funciona con los modelos de OpenAI y con muchos otros.
website: https://openai.github.io/openai-agents-python/
company: openai
logo_url: ''
category: ai-agents
category_name: Agentes de IA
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

El Agents SDK es el sucesor listo para producción del experimento anterior de OpenAI, Swarm. Mantiene reducido el número de conceptos: un agente es un modelo con instrucciones y herramientas, un traspaso pasa una conversación a otro agente, una barrera de seguridad valida la entrada o la salida, y una sesión guarda la memoria entre turnos. Un bucle ejecutor llama al modelo, ejecuta las llamadas a herramientas y continúa hasta que el agente produce una respuesta final.

El seguimiento está integrado, así que cada ejecución registra llamadas al modelo, llamadas a herramientas y traspasos que puedes inspeccionar en el panel de OpenAI o enviar a otras herramientas de observabilidad. Las herramientas pueden ser funciones de Python, herramientas alojadas como la búsqueda web y la búsqueda de archivos, o servidores MCP, y el SDK admite agentes de voz con la Realtime API. A pesar del nombre, no está atado a un solo proveedor: puede llamar a otros modelos mediante una interfaz compatible.

Es gratuito y de código abierto con licencia MIT, y solo pagas por el uso de los modelos. El SDK es un buen punto de partida para desarrolladores que quieren una forma sencilla y legible de crear flujos de varios agentes sin aprender un framework grande. Los equipos que necesitan grafos de larga duración con estado y ejecución duradera pueden preferir una herramienta más pesada como LangGraph.
