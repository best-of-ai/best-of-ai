---
title: 'Agent Development Kit'
name: 'Agent Development Kit'
subtitle: 'Google''s open-source, code-first toolkit for building, testing and deploying AI agents'
slug: 'google-adk'
description: 'Agent Development Kit (ADK) is Google''s open-source framework for building agents and multi-agent systems in Python, Java, Go and TypeScript. It is tuned for Gemini and Google Cloud but works with other models, and it includes evaluation and deployment tools.'
website: 'https://google.github.io/adk-docs/'
company: 'google'
logo_url: ''
category: 'ai-agents'
category_name: 'AI Agents'
price: 'Free'
featured: false
rank: 6
alternatives:
  - langgraph
  - crewai
  - autogen-ai
  - smolagents
  - openai-agents-sdk
date: '2026-12-31'
tags: [ai_agent, automation, autonomous, ai_assistants, agents, multi_agent, task_automation, orchestration, agentic, open_source, cloud_based, model_based, community_driven]
---

ADK is the framework Google uses internally for its agent products, released as open source. You define agents in code, give them tools, and compose them into workflows: sequential and parallel pipelines, loops, and teams of agents that delegate to each other. Because agents are ordinary code, they are easy to version, test and review, which appeals to software engineers who dislike drag-and-drop builders.

The kit comes with a local developer interface for running and inspecting agents, a way to define evaluation sets and score agent behavior, and built-in support for sessions and memory. It supports MCP for tools and the Agent2Agent protocol for talking to agents built with other frameworks. Deployment paths include Cloud Run, containers and Vertex AI Agent Engine, so the step from laptop to production is short on Google Cloud.

ADK is free under the Apache 2.0 license. Gemini models are the default, but it also works with other models through LiteLLM and similar connectors. It is a sensible pick for teams already on Google Cloud or Gemini, or anyone who wants a code-first framework with evaluation built in. It is younger than LangChain and LangGraph, so the third-party ecosystem is smaller.
