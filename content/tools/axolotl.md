---
title: 'Axolotl'
name: 'Axolotl'
subtitle: 'Config-driven open-source tool for fine-tuning language models across many methods and GPUs'
slug: 'axolotl'
description: 'Axolotl is an open-source framework that fine-tunes language models from a single YAML configuration file. It supports full fine-tuning, LoRA and QLoRA, preference tuning and reinforcement learning, and scales from one GPU to many.'
website: 'https://axolotl.ai'
logo_url: ''
category: 'devtools'
category_name: 'DevTools'
price: 'Free'
featured: false
rank: 6
alternatives:
  - together-ai
  - amazon-sagemaker
  - vertex-ai
  - replicate
  - weights-biases
date: '2026-12-31'
tags: [developer_tools, code_generation, infrastructure, deployment, development, devops, ci_cd, cloud, api, open_source, machine_learning, nlp, training, model_based, community_driven]
---

Axolotl is built around a simple idea: describe a training run in a YAML file and let the tool handle the rest. The file names the base model, the datasets and their formats, the method and the hyperparameters, and Axolotl takes care of tokenizing, packing samples, launching the job and saving the result. That makes runs easy to reproduce, share and tweak, which is why it is popular with people who tune models regularly.

It supports a wide range of methods, including full fine-tuning, LoRA and QLoRA, preference optimization methods such as DPO, and reinforcement learning for reasoning models. It builds on the Hugging Face stack and adds support for multi-GPU and multi-node training with tools such as DeepSpeed and FSDP, long context lengths, quantization and many open model families. Community recipes make a good starting point for popular models.

Axolotl is free and open source. It asks for more setup knowledge than a notebook-based tool like Unsloth, and in return it gives finer control over the training setup. It fits ML engineers and small teams who fine-tune open models on rented GPUs or their own servers and want a repeatable configuration instead of ad hoc scripts.
