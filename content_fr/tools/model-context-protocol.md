---
title: Model Context Protocol
name: Model Context Protocol
subtitle: Standard ouvert pour relier les applications d'IA aux outils, aux données et aux prompts via une interface commune
slug: model-context-protocol
description: Le Model Context Protocol (MCP) est un standard ouvert pour relier les applications d'IA à des outils et à des sources de données externes. Un serveur expose des outils, des ressources et des prompts, et tout client compatible, comme un assistant ou un IDE, peut les utiliser sans code d'intégration sur mesure.
website: https://modelcontextprotocol.io
company: anthropic
logo_url: ''
category: devtools
category_name: Outils de développement
price: Free
featured: false
rank: 9
alternatives:
- composio-ai
- zapier-mcp
- langchain
- llamaindex
- e2b-ai
date: '2026-12-31'
tags:
- developer_tools
- code_generation
- infrastructure
- deployment
- development
- devops
- ci_cd
- cloud
- api
- customizable
- integrations
- model_based
i18n_source: '07c0de86da85'
---

MCP est né comme la réponse d'Anthropic à un problème récurrent : chaque application d'IA avait besoin de son propre connecteur sur mesure vers chaque outil. Le protocole définit une façon commune pour un client, comme un assistant de chat ou un éditeur de code, de dialoguer avec un serveur qui propose des capacités. Un serveur peut exposer des outils que le modèle peut appeler, des ressources qu'il peut lire et des modèles de prompts réutilisables, le tout décrit dans un format standard au-dessus de JSON-RPC.

L'interface étant partagée, un serveur fonctionne avec de nombreux clients et un client peut utiliser des milliers de serveurs. Il existe des serveurs pour les bases de données, les systèmes de fichiers, GitHub, Slack, les navigateurs, les plateformes cloud et d'innombrables applications métier, et des SDK officiels existent pour Python, TypeScript, Java, C#, Go et d'autres langages. Les serveurs distants utilisent HTTP avec une autorisation fondée sur OAuth : ils peuvent donc être hébergés par un éditeur plutôt qu'exécutés en local.

MCP est ouvert et gratuit, et il est désormais placé sous la gouvernance de l'Agentic AI Foundation de la Linux Foundation, avec le soutien d'Anthropic, d'OpenAI, de Google, de Microsoft et de bien d'autres. Bien l'utiliser demande de la prudence : un outil connecté peut lire des données privées ou agir, si bien que les permissions, la confiance accordée au serveur et la protection contre l'injection de prompts comptent. C'est de plus en plus la façon par défaut de donner à un agent accès au monde extérieur.
