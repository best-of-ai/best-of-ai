---
title: 'DSPy'
name: 'DSPy'
subtitle: 'Stanford''s open-source framework for programming language models and optimizing prompts automatically'
slug: 'dspy'
description: 'DSPy is an open-source framework from Stanford NLP for building language model programs. You declare what each step should do as a typed signature and compose modules, then an optimizer tunes the prompts, examples or weights against a metric you define.'
website: 'https://dspy.ai'
logo_url: ''
category: 'devtools'
category_name: 'DevTools'
price: 'Free'
featured: false
rank: 6
alternatives:
  - langchain
  - llamaindex
  - haystack
  - promptfoo
  - humanloop
date: '2026-12-31'
tags: [developer_tools, code_generation, infrastructure, deployment, development, devops, ci_cd, cloud, api, open_source, nlp, model_based, community_driven]
---

DSPy starts from the complaint that hand-written prompts are brittle: change the model or the data and the prompt stops working. Instead of writing prompt text, you write a signature that says what goes in and what comes out, such as a question and a short answer, and choose a module like Predict, ChainOfThought or ReAct. The framework turns that into prompts for whichever model you use, so the same program can run on different models.

The distinctive part is optimization. You supply a handful of examples and a metric that scores outputs, and an optimizer such as MIPROv2 or GEPA searches for better instructions and few-shot examples, or fine-tunes weights, to raise the score. This makes pipelines like retrieval-augmented generation, classification and agent loops more systematic to improve, and it makes switching models a re-optimization rather than a rewrite.

DSPy is free and open source under the MIT license and works with most model providers through LiteLLM. It rewards people who are comfortable thinking in terms of metrics and evaluation sets, and it has a steeper learning curve than calling a model directly. Teams with measurable tasks and some labeled data get the most from it.
