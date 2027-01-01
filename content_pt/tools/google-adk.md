---
title: Agent Development Kit
name: Agent Development Kit
subtitle: O conjunto de ferramentas de código aberto do Google, centrado em código, para criar, testar e publicar agentes de IA
slug: google-adk
description: O Agent Development Kit (ADK) é o framework de código aberto do Google para criar agentes e sistemas multiagente em Python, Java, Go e TypeScript. É ajustado para o Gemini e o Google Cloud, mas funciona com outros modelos, e inclui ferramentas de avaliação e implantação.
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

O ADK é o framework que o Google usa internamente em seus produtos de agentes, lançado como código aberto. Você define os agentes em código, dá ferramentas a eles e os combina em fluxos: pipelines sequenciais e paralelos, laços e equipes de agentes que delegam trabalho entre si. Como os agentes são código comum, é fácil versioná-los, testá-los e revisá-los, o que atrai engenheiros de software que não gostam de construtores de arrastar e soltar.

O kit traz uma interface local para desenvolvedores rodarem e inspecionarem agentes, uma forma de definir conjuntos de avaliação e pontuar o comportamento dos agentes, e suporte embutido a sessões e memória. Aceita MCP para ferramentas e o protocolo Agent2Agent para conversar com agentes criados em outros frameworks. Os caminhos de implantação incluem Cloud Run, contêineres e o Vertex AI Agent Engine, então o passo do notebook à produção é curto no Google Cloud.

O ADK é gratuito sob a licença Apache 2.0. Os modelos Gemini são o padrão, mas também funciona com outros modelos por meio do LiteLLM e conectores semelhantes. É uma escolha sensata para equipes que já estão no Google Cloud ou no Gemini, ou para quem quer um framework centrado em código com avaliação embutida. É mais jovem que LangChain e LangGraph, então o ecossistema de terceiros é menor.
