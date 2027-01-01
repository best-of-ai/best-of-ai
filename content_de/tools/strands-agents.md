---
title: Strands Agents
name: Strands Agents
subtitle: AWS' quelloffenes SDK, das Agenten mit einem modellgesteuerten Ansatz in wenigen Codezeilen baut
slug: strands-agents
description: Strands Agents ist ein quelloffenes SDK von AWS zum Bauen von KI-Agenten. Es verfolgt einen modellgesteuerten Ansatz, bei dem das Sprachmodell selbst plant und Werkzeuge auswählt, unterstützt viele Modellanbieter und MCP und läuft vom Laptop bis zu AWS-Diensten wie Bedrock AgentCore.
website: https://strandsagents.com
company: amazon
logo_url: ''
category: ai-agents
category_name: KI-Agenten
price: Free
featured: false
rank: 5
alternatives:
- langgraph
- crewai
- autogen-ai
- smolagents
- amazon-bedrock-agentcore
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
- nlp
- model_based
- community_driven
i18n_source: '8f3bd8626207'
---

Strands Agents beruht auf der Idee, dass moderne Modelle selbst planen und Werkzeuge wählen können, sodass der Entwickler vor allem einen Prompt und eine Menge an Werkzeugen liefert, statt ein Flussdiagramm zu zeichnen. Ein einfacher Agent braucht nur wenige Zeilen Python: Du wählst ein Modell, listest die erlaubten Werkzeuge auf und rufst den Agenten mit einer Aufgabe auf. Das SDK führt die Schleife aus Denken, Tool-Aufrufen und Beobachtung aus, bis die Arbeit erledigt ist.

Es ist nicht auf AWS beschränkt. Es unterstützt Amazon Bedrock, Anthropic, OpenAI, Ollama und andere Anbieter, macht jede Python-Funktion zu einem Werkzeug und arbeitet mit MCP-Servern und dem Agent2Agent-Protokoll. Für größere Entwürfe bietet es Muster für mehrere Agenten wie Agenten als Werkzeuge, Schwärme und Graphen und gibt OpenTelemetry-Traces zur Beobachtbarkeit aus. Neben Python gibt es eine TypeScript-Version.

Strands ist unter der Apache-2.0-Lizenz kostenlos. AWS nutzt es in eigenen Agentenprodukten, und es lässt sich leicht auf Lambda, in Containern und auf Bedrock AgentCore bereitstellen. Es passt zu Entwicklern, die ein minimales, lesbares Framework bevorzugen und bereits AWS nutzen. Teams, die einen expliziten, deterministischen Kontrollfluss brauchen, finden vielleicht ein graphbasiertes Werkzeug passender.
