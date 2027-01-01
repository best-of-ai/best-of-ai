---
title: OpenAI Agents SDK
name: OpenAI Agents SDK
subtitle: OpenAIs schlankes Open-Source-Framework zum Bauen von Agenten mit Übergaben, Guardrails und Tracing
slug: openai-agents-sdk
description: Das OpenAI Agents SDK ist ein kleines quelloffenes Framework in Python und JavaScript zum Bauen von Agenten, die Werkzeuge nutzen, Arbeit an andere Agenten übergeben, Ein- und Ausgaben mit Guardrails prüfen und Traces aufzeichnen. Es arbeitet mit OpenAI-Modellen und mit vielen anderen.
website: https://openai.github.io/openai-agents-python/
company: openai
logo_url: ''
category: ai-agents
category_name: KI-Agenten
price: Free
featured: false
rank: 7
alternatives:
- langgraph
- crewai
- autogen-ai
- smolagents
- agno-ai
date: '2026-12-31'
tags:
- ai_agent
- automation
- autonomous
- ai_assistants
- agents
- multi_agent
- task_automation
- orchestration
- agentic
- open_source
- model_based
- community_driven
i18n_source: '2a4561b76909'
---

Das Agents SDK ist der produktionsreife Nachfolger von OpenAIs früherem Experiment Swarm. Es hält die Zahl der Konzepte klein: Ein Agent ist ein Modell mit Anweisungen und Werkzeugen, eine Übergabe reicht ein Gespräch an einen anderen Agenten weiter, ein Guardrail prüft Eingabe oder Ausgabe, und eine Sitzung bewahrt das Gedächtnis über mehrere Runden. Eine Runner-Schleife ruft das Modell auf, führt Tool-Aufrufe aus und macht weiter, bis der Agent eine endgültige Antwort liefert.

Tracing ist eingebaut, jeder Lauf zeichnet also Modellaufrufe, Tool-Aufrufe und Übergaben auf, die du im OpenAI-Dashboard ansehen oder an andere Observability-Werkzeuge senden kannst. Werkzeuge können Python-Funktionen, gehostete Werkzeuge wie Websuche und Dateisuche oder MCP-Server sein, und das SDK unterstützt Sprachagenten auf der Realtime API. Trotz des Namens ist es nicht an einen Anbieter gebunden: Es kann über eine kompatible Schnittstelle andere Modelle aufrufen.

Es ist kostenlos und quelloffen unter der MIT-Lizenz, und du zahlst nur die Modellnutzung. Das SDK ist ein guter Ausgangspunkt für Entwickler, die einen einfachen, lesbaren Weg zu Multi-Agenten-Workflows suchen, ohne ein großes Framework zu lernen. Teams, die langlaufende Graphen mit Zustand und dauerhafter Ausführung brauchen, bevorzugen vielleicht ein schwereres Werkzeug wie LangGraph.
