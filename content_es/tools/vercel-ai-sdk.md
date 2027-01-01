---
title: Vercel AI SDK
name: Vercel AI SDK
subtitle: Conjunto de herramientas de TypeScript con una sola API para muchos proveedores de IA, ganchos de interfaz de chat con streaming y salida estructurada tipada
slug: vercel-ai-sdk
description: El AI SDK es un conjunto de herramientas de TypeScript de código abierto de Vercel para crear funciones de IA en aplicaciones web. Ofrece una única interfaz para muchos proveedores de modelos, transmite las respuestas a interfaces de React, Vue, Svelte y Angular, y admite llamadas a herramientas, salida estructurada y agentes.
website: https://ai-sdk.dev
company: vercel
logo_url: ''
category: devtools
category_name: Herramientas para desarrolladores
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

El AI SDK resuelve los problemas de fontanería que surgen al poner un modelo de lenguaje detrás de una aplicación web. Su biblioteca principal ofrece funciones como generateText, streamText y generateObject que se ven igual venga el modelo de OpenAI, Anthropic, Google, Mistral o un servidor local, así que cambiar de proveedor es un cambio de una línea. La salida estructurada se comprueba contra un esquema, de modo que obtienes objetos tipados en lugar de cadenas sueltas.

En el lado de la interfaz, ganchos como useChat y useCompletion se encargan del streaming de tokens, el estado de los mensajes, los reintentos y los resultados de herramientas en React y otros frameworks, lo que elimina mucho código repetitivo de las interfaces de chat. El SDK también cubre las llamadas a herramientas, los bucles de agentes de varios pasos, los clientes MCP, la generación de imágenes y voz, los embeddings y el middleware para caché y barreras de seguridad. Funciona en Node, en entornos de ejecución en el borde y en plataformas sin servidor.

Es gratuito y de código abierto, y solo pagas a los proveedores de modelos. Lo mantiene Vercel y funciona en cualquier sitio, aunque sus ejemplos se inclinan hacia Next.js y el AI Gateway de Vercel. Es una elección obvia para equipos de JavaScript y TypeScript que incorporan funciones de chat o generativas en productos web, y menos relevante para el trabajo centrado en Python.
