---
title: Model Context Protocol
name: Model Context Protocol
subtitle: Padrão aberto para conectar aplicações de IA a ferramentas, dados e prompts por meio de uma interface comum
slug: model-context-protocol
description: O Model Context Protocol (MCP) é um padrão aberto para conectar aplicações de IA a ferramentas e fontes de dados externas. Um servidor expõe ferramentas, recursos e prompts, e qualquer cliente compatível, como um assistente ou uma IDE, pode usá-los sem código de integração sob medida.
website: https://modelcontextprotocol.io
company: anthropic
logo_url: ''
category: devtools
category_name: Ferramentas para desenvolvedores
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

O MCP nasceu como a resposta da Anthropic a um problema repetido: toda aplicação de IA precisava de um conector próprio para cada ferramenta. O protocolo define uma forma comum de um cliente, como um assistente de chat ou um editor de código, conversar com um servidor que oferece capacidades. Um servidor pode expor ferramentas que o modelo pode chamar, recursos que ele pode ler e modelos de prompts reutilizáveis, tudo descrito em um formato padrão sobre JSON-RPC.

Como a interface é compartilhada, um servidor funciona com muitos clientes e um cliente pode usar milhares de servidores. Há servidores para bancos de dados, sistemas de arquivos, GitHub, Slack, navegadores, plataformas de nuvem e inúmeros aplicativos empresariais, e existem SDKs oficiais para Python, TypeScript, Java, C#, Go e outras linguagens. Servidores remotos usam HTTP com autorização baseada em OAuth, então podem ser hospedados por um fornecedor em vez de rodar localmente.

O MCP é aberto e gratuito e agora é governado pela Agentic AI Foundation, da Linux Foundation, com apoio da Anthropic, OpenAI, Google, Microsoft e muitos outros. Usá-lo bem exige cuidado: uma ferramenta conectada pode ler dados privados ou executar ações, então importam as permissões, a confiança no servidor e a proteção contra injeção de prompt. Cada vez mais, é a forma padrão de dar a um agente acesso ao mundo externo.
