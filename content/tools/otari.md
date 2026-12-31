---
title: 'Otari'
name: 'Otari'
subtitle: 'Open-source AI gateway from Mozilla AI for any model with keys, budgets and usage tracking'
slug: 'otari'
description: 'Otari is an open-source AI gateway that exposes one OpenAI and Anthropic compatible endpoint for more than 40 providers. It adds virtual keys, budgets, guardrails and usage tracking, and you can host it yourself or use the hosted version.'
website: 'https://otari.ai'
logo_url: ''
category: 'devtools'
category_name: 'DevTools'
price: 'Free'
featured: false
rank: 5
alternatives:
  - openrouter
  - litellm
  - portkey
  - helicone
  - cloudflare-ai-gateway
date: '2026-12-06'
tags: [developer_tools, code_generation, infrastructure, deployment, development, devops, ci_cd, cloud, api, open_source, community_driven]
---

Otari sits between your applications and model providers. It authenticates each request, resolves provider credentials that stay behind the gateway, enforces budgets before the call goes out and records usage afterward. Provider calls go through any-llm, Mozilla AI's library.

You can issue revocable keys scoped to a user, workspace or model, set routing policies with fallbacks, compare models in a playground and watch spend by model. A command line tool connects Claude Code, Codex, OpenCode and pi to the gateway with one setup command.

It is released under the Apache-2.0 license and runs with your own database and provider keys, with a hosted option from Mozilla AI. That puts Otari in the same space as LiteLLM, Portkey and OpenRouter, and it differs by being fully self-hostable and open source.
