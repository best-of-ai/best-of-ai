---
title: 'Semantic Kernel'
name: 'Semantic Kernel'
subtitle: 'Microsoft''s open-source SDK for adding AI models, plugins and agents to C#, Python and Java apps'
slug: 'semantic-kernel'
description: 'Semantic Kernel is Microsoft''s open-source SDK for integrating language models into applications written in C#, Python and Java. It connects to many model providers, lets you expose your own code as plugins the model can call, and includes agent and process frameworks.'
website: 'https://learn.microsoft.com/semantic-kernel/'
company: 'microsoft'
logo_url: ''
category: 'devtools'
category_name: 'DevTools'
price: 'Free'
featured: false
rank: 6
alternatives:
  - langchain
  - llamaindex
  - autogen-ai
  - haystack
  - langgraph
date: '2026-12-31'
tags: [developer_tools, code_generation, infrastructure, deployment, development, devops, ci_cd, cloud, api, open_source, nlp, model_based, community_driven, extensible]
---

Semantic Kernel was built for enterprise developers who work in .NET and Java as much as in Python. It wraps access to models from Azure OpenAI, OpenAI, Hugging Face and others, and its central idea is the plugin: you write ordinary functions in your own code and describe them, and the model decides when to call them through function calling. That makes it a natural way to connect an assistant to existing business systems.

Around that core sit memory and vector store connectors, prompt templates, filters for logging and safety checks, an agent framework for single and multi-agent conversations, and a process framework for structured, long-running workflows. It integrates with Azure services and supports MCP. The consistent API across three languages is its main strength for teams that mix them.

It is free and open source under the MIT license. Microsoft has since introduced the Microsoft Agent Framework, which builds on ideas from Semantic Kernel and AutoGen, so new projects should look at both and decide which to adopt. Semantic Kernel remains a solid choice for .NET shops that want a supported, Microsoft-backed SDK for production AI features.
