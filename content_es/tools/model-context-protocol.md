---
title: Model Context Protocol
name: Model Context Protocol
subtitle: Estándar abierto para conectar aplicaciones de IA con herramientas, datos y prompts mediante una interfaz común
slug: model-context-protocol
description: El Model Context Protocol (MCP) es un estándar abierto para conectar aplicaciones de IA con herramientas y fuentes de datos externas. Un servidor expone herramientas, recursos y prompts, y cualquier cliente compatible, como un asistente o un IDE, puede usarlos sin código de integración a medida.
website: https://modelcontextprotocol.io
company: anthropic
logo_url: ''
category: devtools
category_name: Herramientas para desarrolladores
price: Free
featured: false
rank: 9
alternatives:
- composio-ai
- zapier-mcp
- langchain
- llamaindex
- e2b-ai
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
- customizable
- integrations
- model_based
i18n_source: '07c0de86da85'
---

MCP nació como la respuesta de Anthropic a un problema repetido: cada aplicación de IA necesitaba su propio conector a medida para cada herramienta. El protocolo define una forma común de que un cliente, como un asistente de chat o un editor de código, hable con un servidor que ofrece capacidades. Un servidor puede exponer herramientas que el modelo puede llamar, recursos que puede leer y plantillas de prompts reutilizables, todo descrito en un formato estándar sobre JSON-RPC.

Como la interfaz es compartida, un servidor funciona con muchos clientes y un cliente puede usar miles de servidores. Hay servidores para bases de datos, sistemas de archivos, GitHub, Slack, navegadores, plataformas en la nube y un sinfín de aplicaciones empresariales, y existen SDK oficiales para Python, TypeScript, Java, C#, Go y otros lenguajes. Los servidores remotos usan HTTP con autorización basada en OAuth, de modo que puede alojarlos un proveedor en lugar de ejecutarse en local.

MCP es abierto y gratuito, y ahora lo gobierna la Agentic AI Foundation de la Linux Foundation, con el apoyo de Anthropic, OpenAI, Google, Microsoft y muchos más. Usarlo bien exige cuidado: una herramienta conectada puede leer datos privados o realizar acciones, así que importan los permisos, la confianza en el servidor y la protección frente a la inyección de prompts. Cada vez es más la forma por defecto de dar a un agente acceso al mundo exterior.
