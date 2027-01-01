---
title: Model Context Protocol
name: Model Context Protocol
subtitle: Offener Standard, der KI-Anwendungen über eine gemeinsame Schnittstelle mit Werkzeugen, Daten und Prompts verbindet
slug: model-context-protocol
description: Das Model Context Protocol (MCP) ist ein offener Standard, um KI-Anwendungen mit externen Werkzeugen und Datenquellen zu verbinden. Ein Server stellt Werkzeuge, Ressourcen und Prompts bereit, und jeder kompatible Client wie ein Assistent oder eine IDE kann sie ohne eigenen Integrationscode nutzen.
website: https://modelcontextprotocol.io
company: anthropic
logo_url: ''
category: devtools
category_name: Entwicklertools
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

MCP entstand als Antwort von Anthropic auf ein wiederkehrendes Problem: Jede KI-Anwendung brauchte für jedes Werkzeug einen eigenen Konnektor. Das Protokoll legt einen gemeinsamen Weg fest, auf dem ein Client, etwa ein Chat-Assistent oder ein Code-Editor, mit einem Server spricht, der Fähigkeiten anbietet. Ein Server kann Werkzeuge bereitstellen, die das Modell aufrufen darf, Ressourcen, die es lesen kann, und wiederverwendbare Prompt-Vorlagen, alles in einem Standardformat über JSON-RPC beschrieben.

Weil die Schnittstelle gemeinsam ist, funktioniert ein Server mit vielen Clients, und ein Client kann Tausende Server nutzen. Es gibt Server für Datenbanken, Dateisysteme, GitHub, Slack, Browser, Cloud-Plattformen und unzählige Geschäftsanwendungen, und offizielle SDKs für Python, TypeScript, Java, C#, Go und weitere Sprachen. Remote-Server nutzen HTTP mit OAuth-basierter Autorisierung und können deshalb von einem Anbieter gehostet statt lokal betrieben werden.

MCP ist offen und kostenlos und wird inzwischen unter der Agentic AI Foundation der Linux Foundation geführt, mit Unterstützung von Anthropic, OpenAI, Google, Microsoft und vielen anderen. Gut damit umzugehen erfordert Sorgfalt: Ein verbundenes Werkzeug kann private Daten lesen oder Aktionen ausführen, daher zählen Berechtigungen, das Vertrauen in den Server und der Schutz vor Prompt Injection. Zunehmend ist es der Standardweg, einem Agenten Zugang zur Außenwelt zu geben.
