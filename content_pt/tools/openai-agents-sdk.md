---
title: OpenAI Agents SDK
name: OpenAI Agents SDK
subtitle: O framework leve e de código aberto da OpenAI para criar agentes com transferências, barreiras de proteção e rastreamento
slug: openai-agents-sdk
description: O OpenAI Agents SDK é um framework pequeno e de código aberto, em Python e JavaScript, para criar agentes que usam ferramentas, passam trabalho a outros agentes, verificam entradas e saídas com barreiras de proteção e registram rastros. Funciona com os modelos da OpenAI e com muitos outros.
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

O Agents SDK é o sucessor pronto para produção do experimento anterior da OpenAI, o Swarm. Mantém pequeno o número de conceitos: um agente é um modelo com instruções e ferramentas, uma transferência passa uma conversa para outro agente, uma barreira de proteção valida a entrada ou a saída, e uma sessão guarda a memória entre turnos. Um laço executor chama o modelo, executa as chamadas de ferramentas e continua até o agente produzir uma resposta final.

O rastreamento é embutido, então cada execução registra chamadas ao modelo, chamadas de ferramentas e transferências, que você pode inspecionar no painel da OpenAI ou enviar para outras ferramentas de observabilidade. As ferramentas podem ser funções em Python, ferramentas hospedadas como busca na web e busca de arquivos, ou servidores MCP, e o SDK aceita agentes de voz na Realtime API. Apesar do nome, não é preso a um provedor: pode chamar outros modelos por uma interface compatível.

É gratuito e de código aberto sob a licença MIT, e você paga só pelo uso dos modelos. O SDK é um bom ponto de partida para desenvolvedores que querem um jeito simples e legível de criar fluxos de vários agentes sem aprender um framework grande. Equipes que precisam de grafos de longa duração, com estado e execução durável, podem preferir uma ferramenta mais pesada como o LangGraph.
