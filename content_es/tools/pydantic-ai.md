---
title: Pydantic AI
name: Pydantic AI
subtitle: Framework de agentes en Python con tipado seguro del equipo de Pydantic, con salidas estructuradas validadas
slug: pydantic-ai
description: Pydantic AI es un framework de Python para crear agentes, del equipo que está detrás de Pydantic. Usa las anotaciones de tipos y los modelos de Pydantic para validar entradas, argumentos de herramientas y salidas estructuradas, funciona con muchos proveedores de modelos y se integra con la plataforma de observabilidad Logfire.
website: https://ai.pydantic.dev
logo_url: ''
category: ai-agents
category_name: Agentes de IA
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

Pydantic AI pretende que crear con modelos de lenguaje se sienta como escribir Python normal y bien tipado. Un agente se declara con un modelo, instrucciones, las herramientas que puede llamar y el tipo de resultado que debe devolver, y el framework valida la salida del modelo frente a ese tipo y reintenta cuando no se ajusta. Si ya usas Pydantic o FastAPI, los patrones te resultarán familiares, y tu editor puede detectar muchos errores antes de que ejecutes nada.

No depende de un modelo concreto y admite OpenAI, Anthropic, Google, Mistral, Ollama y muchos otros proveedores. Entre sus funciones están la inyección de dependencias para pasar conexiones de base de datos o ajustes a las herramientas, el streaming de salida estructurada, el soporte de MCP y una biblioteca de evaluación para probar el comportamiento de los agentes. Para trabajos de larga duración puede integrarse con herramientas de ejecución duradera como Temporal, y hay grafos para cuando necesitas un flujo de control explícito.

El framework es gratuito y de código abierto con licencia MIT. La empresa de Pydantic también ofrece Logfire, un servicio de observabilidad que traza las ejecuciones de los agentes, aunque su uso es opcional. Pydantic AI va bien para desarrolladores de Python que valoran el tipado seguro y la capacidad de prueba y quieren algo más ligero que un framework de agentes grande. Su ecosistema de integraciones ya hechas es menor que el de LangChain.
