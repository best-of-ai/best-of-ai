---
title: 'OpenAI Agents SDK'
name: 'OpenAI Agents SDK'
subtitle: 'OpenAI''s lightweight open-source framework for building agents with handoffs, guardrails and tracing'
slug: 'openai-agents-sdk'
description: 'The OpenAI Agents SDK is a small open-source framework, in Python and JavaScript, for building agents that use tools, hand work to other agents, check inputs and outputs with guardrails, and record traces. It works with OpenAI models and with many others.'
website: 'https://openai.github.io/openai-agents-python/'
company: 'openai'
logo_url: ''
category: 'ai-agents'
category_name: 'AI Agents'
price: 'Free'
featured: false
rank: 7
alternatives:
  - langgraph
  - crewai
  - autogen-ai
  - smolagents
  - agno-ai
date: '2026-12-31'
tags: [ai_agent, automation, autonomous, ai_assistants, agents, multi_agent, task_automation, orchestration, agentic, open_source, model_based, community_driven]
---

The Agents SDK is the production successor to OpenAI's earlier experiment, Swarm. It keeps the number of concepts small: an agent is a model with instructions and tools, a handoff passes a conversation to another agent, a guardrail validates input or output, and a session keeps memory across turns. A runner loop calls the model, executes tool calls and continues until the agent produces a final answer.

Tracing is built in, so each run records model calls, tool calls and handoffs that you can inspect in the OpenAI dashboard or send to other observability tools. Tools can be Python functions, hosted tools such as web search and file search, or MCP servers, and the SDK supports voice agents on the Realtime API. Despite the name, it is not tied to one provider: it can call other models through a compatible interface.

It is free and open source under the MIT license, and you pay only for the model usage. The SDK is a good starting point for developers who want a simple, readable way to build multi-agent workflows without learning a large framework. Teams that need long-running, stateful graphs with durable execution may prefer a heavier tool such as LangGraph.
