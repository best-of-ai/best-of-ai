---
title: Strands Agents
name: Strands Agents
subtitle: O SDK de código aberto da AWS que cria agentes com uma abordagem guiada pelo modelo em poucas linhas de código
slug: strands-agents
description: O Strands Agents é um SDK de código aberto da AWS para criar agentes de IA. Adota uma abordagem guiada pelo modelo, em que o próprio modelo de linguagem planeja e escolhe as ferramentas, aceita muitos provedores de modelos e MCP, e funciona de um notebook a serviços da AWS como o Bedrock AgentCore.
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

O Strands Agents se baseia na ideia de que os modelos atuais podem planejar e escolher ferramentas sozinhos, então o desenvolvedor fornece principalmente um prompt e um conjunto de ferramentas em vez de desenhar um fluxograma. Um agente básico ocupa poucas linhas de Python: você escolhe um modelo, lista as ferramentas que ele pode usar e chama o agente com uma tarefa. O SDK executa o laço de raciocínio, chamadas de ferramentas e observação até o trabalho terminar.

Não se limita à AWS. Aceita Amazon Bedrock, Anthropic, OpenAI, Ollama e outros provedores, transforma qualquer função Python em ferramenta e funciona com servidores MCP e com o protocolo Agent2Agent. Para projetos maiores oferece padrões com vários agentes, como agentes como ferramentas, enxames e grafos, e emite rastros OpenTelemetry para observabilidade. Há uma versão em TypeScript ao lado da de Python.

O Strands é gratuito sob a licença Apache 2.0. A AWS o usa nos próprios produtos de agentes, e ele é implantado com facilidade no Lambda, em contêineres e no Bedrock AgentCore. Serve para desenvolvedores que preferem um framework mínimo e legível e que já usam a AWS. Equipes que precisam de um fluxo de controle explícito e determinístico podem achar mais adequada uma ferramenta baseada em grafos.
