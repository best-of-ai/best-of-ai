---
title: 'MartLLM'
name: 'MartLLM'
subtitle: 'One OpenAI-compatible key over 1,472 video, image and text models, priced per model'
slug: 'martllm'
description: 'MartLLM is a model marketplace behind one OpenAI-compatible endpoint: 1,472 text, image, video, music and speech models from 124 families, each offered by competing sellers at their own published price. A free catalog and quote call show the price of a request before it runs, and it also speaks the Anthropic protocol.'
website: 'https://martllm.com'
logo_url: ''
category: 'devtools'
category_name: 'DevTools'
price: 'Paid'
featured: false
rank: 5
alternatives:
  - openrouter
  - litellm
  - portkey
  - cloudflare-ai-gateway
  - together-ai
  - eden-ai
date: '2026-12-26'
tags: [developer_tools, infrastructure, api, api_available, model_based, image_generation, video_generation, cloud]
---

MartLLM solves the same problem OpenRouter does for text, but with the media models included: one key and one endpoint instead of an account per vendor. A request names a `vendor/model` id, and because every model is offered by several sellers, it runs against the cheapest live offer rather than a fixed rate card.

Unlike the other entries here, nothing is free to run. Usage starts at $0 but top-ups start at $5, and a failed call is not billed. What is free is the price data: the catalog answers without a key, and `POST /v1/quote` returns the cost of a request body before it is sent, so a caller can price work without a balance. The 313 text models are a minority of the catalog; video and image generation are the bulk of it, and the Anthropic-compatible route lets Claude Code point at the same account.
