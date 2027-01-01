---
title: 'Strands Agents'
name: 'Strands Agents'
subtitle: 'AWS''s open-source SDK that builds agents with a model-driven approach in a few lines of code'
slug: 'strands-agents'
description: 'Strands Agents is an open-source SDK from AWS for building AI agents. It takes a model-driven approach, where the language model plans and picks tools itself, supports many model providers and MCP, and runs from a laptop to AWS services such as Bedrock AgentCore.'
website: 'https://strandsagents.com'
company: 'amazon'
logo_url: ''
category: 'ai-agents'
category_name: 'AI Agents'
price: 'Free'
featured: false
rank: 5
alternatives:
  - langgraph
  - crewai
  - autogen-ai
  - smolagents
  - amazon-bedrock-agentcore
date: '2026-12-31'
tags: [ai_agent, automation, autonomous, ai_assistants, agents, multi_agent, task_automation, orchestration, agentic, open_source, nlp, model_based, community_driven]
---

Strands Agents is built on the idea that modern models can plan and choose tools on their own, so the developer mostly supplies a prompt and a set of tools instead of drawing a flowchart. A basic agent takes a few lines of Python: you pick a model, list the tools it may use, and call the agent with a task. The SDK runs the loop of reasoning, tool calls and observation until the job is done.

It is not limited to AWS. It supports Amazon Bedrock, Anthropic, OpenAI, Ollama and other providers, wraps any Python function as a tool, and works with MCP servers and the Agent2Agent protocol. For larger designs it offers patterns for multiple agents, such as agents-as-tools, swarms and graphs, and it emits OpenTelemetry traces for observability. A TypeScript version is available alongside Python.

Strands is free under the Apache 2.0 license. AWS uses it in its own agent products, and it deploys easily to Lambda, containers and Bedrock AgentCore. It suits developers who prefer a minimal, readable framework and who already use AWS. Teams that need explicit, deterministic control flow may find a graph-based tool a better match.
