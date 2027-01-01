---
title: Qwen Code
name: Qwen Code
subtitle: L'agent de code open source en ligne de commande d'Alibaba, réglé pour les modèles Qwen Coder
slug: qwen-code
description: Qwen Code est un agent de code open source pour le terminal, de l'équipe Qwen d'Alibaba, adapté de Gemini CLI. Il est réglé pour les modèles Qwen Coder, gère les modifications multi-fichiers et les tâches shell, et fonctionne aussi avec d'autres modèles compatibles OpenAI.
website: https://github.com/QwenLM/qwen-code
company: alibaba
logo_url: ''
category: code-assistant
category_name: Assistants de code
price: Free
featured: false
rank: 6
alternatives:
- gemini-cli
- claude-code
- opencode
- codex
- kimi-code
date: '2026-12-31'
tags:
- code_generation
- developer_tools
- productivity
- coding
- programming
- autocomplete
- debugging
- refactoring
- ide
- open_source
- collaboration
- model_based
- community_driven
i18n_source: '9e562a5c3bd0'
---

Qwen Code est un agent en ligne de commande dans la lignée de Gemini CLI et de Claude Code. On le lance dans un projet, on décrit ce que l'on veut en langage courant, et il lit le dépôt, modifie des fichiers, exécute des commandes et des tests, puis rend compte. Il est né comme un fork de Gemini CLI, et l'équipe d'Alibaba a ajusté les prompts et la gestion des outils pour les modèles Qwen Coder.

Il est gratuit et open source sous une licence permissive. La configuration la plus simple se connecte via le service Qwen d'Alibaba et utilise son quota gratuit, mais il accepte aussi n'importe quel point d'accès compatible OpenAI : on peut donc le brancher sur une API hébergée ou sur un modèle local servi par un outil comme Ollama ou vLLM. Des fichiers de contexte permettent de décrire les conventions du projet, et il prend en charge des serveurs MCP pour des outils supplémentaires.

Qwen Code convient quand on veut un agent de terminal open source associé à des modèles de code à poids ouverts, y compris ceux que l'on héberge soi-même. Il est moins mûr que les grands agents commerciaux, et la qualité dépend du modèle utilisé. Les équipes qui emploient déjà des modèles Qwen y trouveront la façon la plus naturelle de les essayer sur de vraies tâches de code.
